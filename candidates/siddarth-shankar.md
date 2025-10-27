# [Siddarth Shankar]

**Applied**: 2025-10-24  
**Role**:  Full stack Engineer  
**Status**: In Progress  
**Last Updated**: 2025-10-27

---
## Assignment
https://github.com/Sriramgosikonda/MinSky_Task

- Creates an event with **N tickets** remaining
    
- Fires **N+5 concurrent booking requests** using `Promise.allSettled()`
    
- Asserts that **exactly N requests succeed** and **5 requests fail**
    
- Verifies the **final bookedTickets count** in the database


```ts
import { pgTable, uuid, text, timestamp, integer, decimal, jsonb } from 'drizzle-orm/pg-core';

export const events = pgTable('events', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  date: timestamp('date').notNull(),
  venue: text('venue').notNull(),
  description: text('description').notNull(),
  totalTickets: integer('total_tickets').notNull(),
  bookedTickets: integer('booked_tickets').notNull().default(0),
  basePrice: decimal('base_price', { precision: 10, scale: 2 }).notNull(),
  currentPrice: decimal('current_price', { precision: 10, scale: 2 }).notNull(),
  floorPrice: decimal('floor_price', { precision: 10, scale: 2 }).notNull(),
  ceilingPrice: decimal('ceiling_price', { precision: 10, scale: 2 }).notNull(),
  pricingRules: jsonb('pricing_rules').notNull(),
});

export const bookings = pgTable('bookings', {
  id: uuid('id').primaryKey().defaultRandom(),
  eventId: uuid('event_id').references(() => events.id).notNull(),
  userEmail: text('user_email').notNull(),
  quantity: integer('quantity').notNull(),
  pricePaid: decimal('price_paid', { precision: 10, scale: 2 }).notNull(),
  createdAt: timestamp('created_at').notNull().defaultNow(),
});
```

- Why no indexing?
- Overselling
---

## Background Snapshot

**Experience**:
**Current**: 
**Location**: 
**Timeline**: 3 weeks notice

**Links**:
- [GitHub](url) -
- [LinkedIn](url)
- [Portfolio/Blog](url) - 

**Why they're looking**:


---

## Conversations


#### Next steps:
Technical pairing session - Wed 2pm
Send them the codebase excerpt tonight

---

### 2025-10-27 - Technical Pairing (90 min)
**Who**: You + Jane  
**Problem**: Debug our slow API endpoint (real issue from last week)

#### How they worked:
- Started by asking clarifying questions (didn't jump to solutions)
- Read existing code carefully, commented on good/bad parts
- Used debugging tools methodically (not randomly changing things)
- When stuck: "Let me think out loud..." then talked through reasoning
- Found the N+1 query issue in 30 min

#### Technical depth:
- Comfortable with our stack (Python/Django/Postgres)
- Suggested 3 solutions with trade-offs for each
- Drew diagrams to explain their thinking
- Knew when to optimize vs when "good enough"

#### Communication style:
- Clear explanations without being condescending
- Asked "Does this make sense?" at right moments
- Open to different approaches when I suggested one
- Admitted "I'd need to research how to implement X"

#### The vibe:
Easy to work with. Would enjoy daily pairing with them.
Felt like they were already on the team.

#### What they asked after:
- "How often do you do this kind of debugging?"
- "What's your testing philosophy?"
Good questions = they're thinking about daily work, not just interview

---

### 2025-10-29 - Team Chat (60 min)
**Who**: Jane + Alice (Senior Dev) + Bob (Product)

#### Team Feedback:

**Alice's take**:
"Strong technical skills, but more importantly - asked great questions 
about our codebase and didn't try to show off. Would trust them with 
complex work. One concern: seemed less interested when Bob talked about 
product strategy."

**Bob's take**:
"Clearly smart, but I couldn't tell if they care about user impact or 
just interesting technical problems. Need to validate they'll think 
about business needs too."

#### What Jane asked the team:
- "What's the most frustrating part of your day?"
- "How do you balance new features vs stability?"
- "Tell me about a recent failure and what you learned"
[These are GREAT questions]

---

## Skills Assessment

### Technical

### Communication


---

## The Questions We Still Have

---




---

## Compensation Discussion

**Their range**: 
**Our range**: 
**Overlap**:



---

## The Gut Check 
### What excites me:
- Would enjoy working with them daily
- Technical skills are solid, not just theoretical
- Team liked them (this matters more than I think)
- Humble but confident - rare combo
- They'd raise our team's bar

### What concerns me:
- Product sense still unclear - need to validate they won't just chase 
  interesting tech problems without business judgment
- "Frustration with slow teammates" resolved by references, but something 
  to watch in first 90 days

### The honest question:
**If they quit in 6 months, would I try to hire them back?**
Yes. Even if it didn't work out, they'd make us better while here.

### Would I want to:
- Have them review my code? 
- Ask them for help when stuck?
- Trust them with critical systems? 

---

## Decision

**→ MOVE FORWARD WITH OFFER**

### Why:
Strong technical foundation + team fit + references confirmed judgment.
The product sense concern is real but coachable - we can give them more
context on business priorities. Their strengths outweigh this gap.

Alice and Bob both said "yes" unprompted. Trust the team's instincts.

### The offer:
- **Role**: Senior Backend Engineer
- **Comp**:
- **Start**: 
- **Call scheduled**: 

### If they decline:

---

## Post-Hire Notes


