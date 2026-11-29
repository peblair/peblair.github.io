---
layout: post
title: "Obtuse-by-Design: Principles for Better AI-Facing Tooling Interfaces"
author: Philip Blair
postSlug: obtuse-by-design
date: 2026-11-29T06:15:00Z
featured: true
draft: false
tags:
  - Featured
  - AI
  - Opinion
  - Programming Languages
description: "Release of zenstack-privacy and a vision for safer software"
---

> **Abstract:** AI agents now write a large share of our code, but they inherit an old weakness: our tooling assumes a human author who remembers everything. Cross-cutting concerns like privacy compliance, data retention, and encryption are exactly where "forgotten things" slip through, both in human- and AI-generated code. This post argues that the verbosity and rigidity developers have historically rejected (think Java's checked exceptions) are now an asset, because agents are eager to please, tolerant of verbose specifications, and highly responsive to error messages. Drawing on a working prototype that extends Prisma/ZenStack with privacy-aware schema annotations and a declarative processing-activity file, I propose four principles for AI-facing tooling: make agents declare everything, reduce their degrees of freedom, write over-descriptive error messages, and flag best-practice violations aggressively at runtime. The goal is to shift human reviewers from hunting for what code forgot to judging what it explicitly says.

The software industry is in a crisis. We have vibe-coded applications being churned out [riddled with vulnerabilities](https://arxiv.org/abs/2606.23130) and compliance gaps, with the onus largely placed on the user to identify them before shipping. AI has a role to play in the gaps left by humans as well, as it [accelerates the discovery of vulnerabilities](https://www.bbc.com/news/articles/cke89jevqm1vo) in software which forms the foundation of what we run every day. Finding a way to mitigate the rate at which these defects appear is becoming existential for software companies globally.

We can broadly classify the source of non-malicious software issues into three categories, which can sometimes overlap[^1]: 

1. integration/specification issues (requirements-level mistakes or problems which exist at or beyond the boundary between a system and its external environment),
2. mistakes/logic bugs (trying to do something but doing it wrong; e.g. adding instead of subtracting), and
3. missing things (not attempting to do something which should be done; e.g. not remembering to encrypt user data). 

(1) and (2) are beyond the scope of this post, but I want to briefly highlight the link between (1) and (3): in principle, (3) is a manifestation of (1) (since if all requirements were specified, you wouldn't be missing anything, by construction), but we live in the real world. If I list "the app should be GDPR-compliant" as a requirement, then there is an _implicit_ addition of all of the requirements that entails.

Needing to not forget things is not a new issue. Full-stack web development has long used various middlewares for doing things like ensuring that every page requires a logged-in user. However, these middleware layers typically are linked to behavior which has an easily-defined failsafe state (e.g. redirecting to the login page). There are many cross-cutting concerns where this is not the case, however. For example, consider database design: user data ought to be encrypted, and privacy legislation means that developers need to ensure that data models are ready for users to exercise their rights to erasure, rectification, access, and so on. Despite this, our database ORMs remain rather primitive. For example, in ZenStack/Prisma, one would write something like,

```prisma
model Customer {
  id        String    @id @default(uuid())
  email     String?
  birthDate DateTime?
  passwordHash String?
  name      String?
  allergies String? // <- NB: GDPR special category data (don't forget that extra protection is required!)
  createdAt DateTime? @default(now())

  orders           Order[]
  subscription     Subscription?
  sentMessages     Message[] @relation("sent")
  receivedMessages Message[] @relation("received")

  @@allow('read', true) // <- oops, no read protection
}

model Order {
  id              String    @id @default(uuid())
  customer        Customer? @relation(fields: [customerId], references: [id])
  customerId      String?

  // These lines have *different* data retention requirements from the user's
  // account, since they are linked to VAT records
  billingName     String? @immutable
  billingAddress  String? @immutable

  deliveryAddress String? // <- Should be deleted when a user deletes their account
                          //    (not needed for tax records)

  total           Int?
  placedAt        DateTime? @default(now())
  completedAt     DateTime?

  shipments       Shipment[]
}
```

And manually write handlers for all of the export, data retention, and so forth. This is clearly a brittle process, but what would the alternative be?

You could imagine an adapted ZenStack/Prisma syntax like the following:

```prisma
// All data on data subject fields is marked as @personal, @pseudonymous, or @nonPersonal.
// Additionally, all personal data must denote its purpose(s) for processing 
// and its closest match within the Fideslang privacy taxonomy.
// All personal data is encrypted in the database, and deletion via crypto-shredding is supported.
model Customer {
  id        String    @id @default(uuid()) @pseudonymous
  subject   Subject   @relation(fields: [subjectId], references: [id]) @subjectLink
  subjectId String    @unique

  email     String?   @personal("user.contact.email",
                        for: ["AccountManagement", "Fulfilment", "OrderBilling",
                              "SubscriptionBilling", "Newsletter", "FraudPrevention",
                              "AdMeasurement"],
                        // explicitly disable individualized encryption of
                        // this field for a stated purpose:
                        unencryptedBecause: "login and support lookups by email address")

  // ....
  // Special category: always encrypted.
  allergies String?   @personal("user.health_and_medical", for: ["MealPreparation"])
  // @contractEnd: used to automatically calculate retention
  closedAt  DateTime? @personal("user.account", for: ["AccountManagement"])
                      @contractEnd

  // ....

  // access control:
  //@@allow('read', true) // <- raises an error unless explicitly overridden, since this is personal data
  @@allow('read,update', subjectId == auth().subjectId)
  @@allow('read', auth().role == 'ADMIN')

  // Mark the data subject that this model is representing
  @@dataSubject("customer")
  // Enumerate user consents
  @@consents(["Newsletter", "MealPreparation", "AdMeasurement"])
}


model Order {
  id              String    @id @default(uuid()) @pseudonymous
  
  // Customer is a @@dataSubject, so we know that this model also needs to mark
  // which data is personal for *all* fields on Order due to this link
  customer        Customer? @relation(fields: [customerId], references: [id])
                            @link(onErase: "detach",
                                  for: ["Fulfilment", "OrderBilling", "FraudPrevention"])
  // ...
}

// not here (see below): YAML file specifying `Fulfilment`, `AccountManagement`, etc. and retention windows
// [YAML file contains the human-judgement elements of conformity, 
//  rather than the purely mechanical ones]
```

Think about what we could do from this. We could:
- Auto-generate handlers for rights requests
- Automate logging of access to personal data
- Automate erasure of data based on retention periods
- Generate up-to-date tables for inclusion in privacy policies
- Generate GDPR Reports of Processing Activity (RoPA) files

There is nothing too groundbreaking about this from a technical standpoint; it is essentially just a simple DSL for privacy-compliant database design. It _would_ however, be a huge pain to write this, which has traditionally been the _actual_ brake on this type of data format being adopted (rather than whether it works or not), as seen by the classic [ire](https://radio-weblogs.com/0122027/stories/2003/04/01/JavasCheckedExceptionsWereAMistake.html) towards checked exceptions in Java.

The thing is, we live in 2026 and have AI agents at our disposal. While humans bristle against rigidity and needing to write over-verbose specifications, AI agents are _eager to please_ (i.e. highly responsive to error messages) and _verbose_.

Herein lies the opportunity. In an era where AI agents write more and more of our lines of code and humans feel like they are drowning in code review, we should embrace their anaesthetization to the pain of fixing error messages and rethink our tooling from the ground up in order to eliminate entire categories of issues for those reviewers to watch out for. If done correctly, we can shift the burden on humans from hunting for gaps in code to reviewing explicit declarations. How can we accomplish this? We ought to adhere to the following principles:

1. **Make agents declare everything.** Whenever possible, a concern should only be able to deviate from the safest possible operation (e.g. leaving data associated with a user unencrypted) if explicitly configured to do so.
2. **Fewer degrees of freedom.** Just like we introduced the concept of middleware into full-stack web applications to remove developers' ability to forget to require a login on a webpage, we can increase the reliability of AI-generated code by being more deliberate about the "sandbox it can play in." The fewer design choices the model can or needs to make, the fewer of those choices it can get wrong. This means that we want our AI agents to _interpret_ as little as possible but rather have them produce output which is compiled in a deterministic way.
3. **Over-descriptive error messages.** While humans also need good error messages, tightening the execution boundaries of AI systems allows us to be more precise with our error messages. By addressing these messages to AI agents (e.g. suggesting to them in plain English that they could try X, Y, or Z), we can reduce escalations to the human user of design questions which ought to be self-evident.
4. **Aggressive use of warnings and extra information.** Rather than documenting best practices, we should flag violations of those best practices at runtime whenever possible. An AI agent is much more responsive to direct feedback it sees when running a test suite than a note buried on the docs website.

To illustrate this, I have [created a beta-release of the above](https://github.com/peblair/zenstack-privacy) database specification language in the form of a [Zenstack](http://zenstack.dev/) plugin (which allows us to extend Prisma). In addition to the above `.prisma` file, it requires a YAML file which defines the processing activity, which isolates most of the critical human judgements in a single place that a human can edit and review (alongside competent legal counsel):

```yaml
regimes: [gdpr]

controller:
  name:    "<legal entity>"
  address: "<registered address>"
  email:   "<privacy contact email>"

gdpr:
  dpo:
    name:    "<DPO name or service>"
    address: "<address>"
    email:   "<DPO email>"
  representative: null
  supervisoryAuthority:
    name:    "<data protection authority>"
    address: "<address>"
    email:   "<complaints email>"
# ...others omitted...
purposes:

  AccountManagement:
    activity:    CustomerAccounts
    description: "Creating and maintaining customer accounts."
    # Data for Record of Processing Activities + Privacy Policy table
    gdpr:        { basis: { type: contract }, requirement: { type: contractual, consequences: "we can't open an account for you" } }    # the account terms
    retention:   { type: afterEnd, via: Customer, duration: 30d, endDescription: "the account is closed" }
    evaluates:   { subjects: [] }
    recipients:  []
    label:       essential.service

  MealPreparation:
    activity:    OrderManagement
    description: "Preparing meals that account for customers' declared allergies."
    # Customer.allergies is health data (GDPR Art. 9): the condition for using it here is
    # explicit consent, so this purpose needs consent despite its contract basis, and a notice.
    gdpr:        { basis: { type: contract }, requirement: { type: none }, specialCategory: { condition: explicitConsent } }
    retention:   { type: afterEnd, via: Order, duration: 0d, endDescription: "the order is completed" }
    evaluates:   { subjects: [] }
    recipients:  []
    cpra:        { permittedSensitiveUse: providingGoodsOrServices }
    notice:      notices/meal-preparation.md
  # ...and the rest...
```

This way, rather than "let's make sure we are deleting the customer account data after the applicable retention window without deleting what's needed for our accounting records," the user can simply declare what those windows are and allow the system to take care of it in a reliable and deterministic way.

Now, imagine an AI agent forgets that `allergies` counts as health data and therefore needs an explicit legal basis:

```prisma
model Customer {
  // ...
  allergies String? @personal("user.health_and_medical", for: ["MealPreparation"])
}
```
The above is fine, but the agent forgets that `user.health_and_medical` is health (special-category) data and only puts the following in `processing.yaml`:

```yaml
MealPreparation:
  description: "Preparing meals that account for customers' declared allergies."
  # No GDPR Art. 9 condition specified
  gdpr: { basis: { type: contract }, requirement: { type: none } }
  # ...
```

What `zen generate` then prints:

```
processing.yaml: purposes.MealPreparation.gdpr: specialCategory is required: MealPreparation uses Customer.allergies (user.health_and_medical), which is GDPR Art. 9 special-category data. Processing special-category data is forbidden unless one of the GDPR Art. 9(2) conditions applies, and the condition is a judgement about this purpose
      Fix: add to the purpose's gdpr block:
             specialCategory: { condition: explicitConsent }
           (most apps; it adds a consent gate on that data), or the condition that applies, with ref: "<law>" where it rests on one
      Valid: explicitConsent, employment, vitalInterests, nonProfit, madePublic, legalClaims, substantialPublicInterest, healthcare, publicHealth, archiving
      See: zenstack-privacy/processing.md § GDPR blocks
```

From this, you can see that after a few iterations, the agent can settle on a specification file which aims to guarantee that, _assuming the data in the processing YAML file is accurate and the plugin's runtime layer is used for all database access_, the database code in the application should conform to the mechanical requirements of GDPR. At the very least, vibe coding an application based on this should give developers more peace of mind than simply asking their agent "make this GDPR compliant."

TO-DO: EXAMPLE GOES HERE


With humans drowning in review as it is, the explicit nature of these declarations allows reviewers to focus on "do I (or my lawyer) agree with this?" rather than, "is there something obvious that we've forgotten here?". This paradigm extends beyond privacy legislation: we could put tool-level guardrails which enforce accessibility (e.g. required alt text on images), help with HIPAA compliance, properly deal with monetary calculations and tax accounting, and more. As software becomes more regulated over time, we may find that these types of frameworks actually give us an opportunity to keep up the pace of innovation without being burdened by the requirements of those regulations.

Is it perfect? No. Agents may opt to fill in "whatever works" in order to make systems compile. This can be partially mitigated by the tone of error messages (thanks to the model's alignment, Claude doesn't like breaking the law, so it may be more likely to think twice before plowing ahead). We need to be able to trust the foundations of these verbose systems themselves (I predict that formal methods will soon be making a comeback in the software ecosystem). Backpressure-driven iterations and extra context consume tokens (though many of those would likely have been spent anyway over a longer period when incrementally moving towards full conformity). Finally, humans are still ultimately responsible for reviewing the accuracy of what these models produce. I claim that it would be easier and safer for all of us, however, if we could spend more time thinking about what these models say and less about what they didn't.

[^1]: c.f. Orthogonal Defect Classification from IBM (_missing_ vs _incorrect_ defect qualifiers)
[^2]: Prisma/Zenstack is a common ORM choice for simple database modeling in JS/TypeScript-based projects.
