# OnTheLine Roadmap

This file is the working priority list for the next phase of OnTheLine.

The goal is to keep the roadmap practical:
- clear next steps
- light planning notes
- visible frontend/backend split
- enough structure to guide decisions without overdesigning

## Current Priority Order

1. Catch Data Model: ~~Logging Guardrails~~ & Weather And Environment Enrichment
2. Fishing sessions
3. Session events such as missed bites and sightings
4. Backend analytics foundations
5. Users table and auth-ready backend design
6. Photo upload infrastructure
7. Supabase authentication integration
8. Fish detection and AI-assisted logging

## Why This Order

- The biggest business value is helping anglers understand what works, where, and under which conditions.
- Session logging is essential because it captures both success and failure, not just catches.
- Better data quality and enrichment make all future analytics more useful.
- Auth matters, but it is not the strongest product differentiator while the app is still private.
- Object detection is exciting, but it will be much stronger once uploads, data structure, and analytics are already in place.

---

## 1. Catch Data Model: ~~Logging Guardrails~~ & Weather And Environment Enrichment


**Why this comes first**

- Analytics are only as good as the data behind them.
- Weather enrichment needs structured fields to attach to.
- Free-text-only inputs will become messy quickly.

**What we need**

- Improve the catch schema in the backend
- Add more structured fields for future analytics
- Add guardrails for technique and similar fields

**Likely backend work**

- Extend [`app/db/models.py`](/Users/mikasie/Documents/GitHub/OnTheLine/app/db/models.py)
- Extend [`app/schemas/catch_schema.py`](/Users/mikasie/Documents/GitHub/OnTheLine/app/schemas/catch_schema.py)
- Extend [`app/core/catch_entity.py`](/Users/mikasie/Documents/GitHub/OnTheLine/app/core/catch_entity.py)
- Update service and route handling in `app/services/` and `app/api/`

**Likely frontend work**

- Update types in [`frontend/src/lib/types.ts`](/Users/mikasie/Documents/GitHub/OnTheLine/frontend/src/lib/types.ts)
- Improve the catch form UX in `frontend/src/features/catches/`
- Add better controls than raw free text where useful

**Suggested shape**

- Keep flexibility, but reduce chaos
- Prefer a hybrid model such as:
  - `technique_category`
  - `technique_detail`

**Good outcome**

- Users can still log catches naturally
- The app gets cleaner data for analytics

---

## 2. Fishing Sessions

**Why this is now a top priority**

- Sessions capture effort, not just outcomes.
- They let us analyze zero-catch trips, which is a major part of the real product value.
- They make analytics much more trustworthy by showing both what worked and what did not.

**What we need**

- A session model in the backend
- The ability to start and end a session
- The ability to attach catches to a session
- Support for completed sessions with zero catches

**Likely backend work**

- Add a `fishing_sessions` table
- Add optional `session_id` on catches
- Add routes and service logic for:
  - create session
  - list sessions
  - fetch one session
  - end session
  - link catches to a session

**Likely frontend work**

- Add a “Start session” flow
- Show active session state in the UI
- Let users log catches into the current session
- Add an “End session” flow
- Add a session detail or summary view later

**Suggested first version**

- Keep `session_id` optional on catches
- Do not force session logging for every user action
- Make it easy for disciplined users to get more value without making the app harder for casual users

**Good outcome**

- We can analyze:
  - catch rate instead of just catch count
  - successful vs unsuccessful sessions
  - time spent under certain conditions
  - technique and area performance with much better context

---

## 3. Session events such as missed bites and sightings 

**Why this matters**

- Catches alone do not tell the full story.
- A missed bite, fish sighting, follow, or lost fish still signals meaningful action.
- This makes OnTheLine more valuable on difficult days, not only on successful ones.

**What we need**

- A broader event model around sessions
- Support for logging non-catch fishing activity
- A clean distinction between landed fish and other action types

**Suggested first event types**

- landed fish
- missed bite
- fish sighting

**Product note**

- Missed bites are especially valuable because they show real opportunity and fish presence.
- This likely means the product evolves from a pure catch logger into a broader fishing event logger.

**Likely backend work**

- Add a session event model, or equivalent typed event support
- Allow event types with different required fields
- Keep catch-specific fields optional for non-catch events

**Likely frontend work**

- Add lightweight logging flows for non-catch events
- Keep the UX extremely fast so logging action does not interrupt fishing
- Distinguish clearly between catches and other event types in the UI

**Good outcome**

- We can later analyze where anglers had action, not just where they landed fish
- Heat maps become much more powerful because they can show effort, action, and catches separately


---

## 4. Backend Analytics Foundations

**Why this comes after enrichment**

- The strongest analytics depend on structured and enriched data.
- Important analytics should become backend-owned once the logic matters across clients.

**What we need**

- Decide which analytics stay frontend-only and which become canonical backend logic
- Add a small number of analytics endpoints, not dozens of narrow ones
- User shold be able to instantly see what has worked in the past under similar conditions for example today on this spot.

**Likely backend work**

- Add analytics-focused service layer code
- Introduce endpoints such as:
  - summary
  - technique performance
  - species performance
  - hotspots
  - environmental patterns

**Likely frontend work**

- Keep lightweight presentation calculations in the frontend
- Switch important cards and views to backend-provided analytics when ready
- Continue refining dashboards in `frontend/src/features/dashboard/`

**Good outcome**

- The frontend stays fast and clean
- The backend owns the heavier and reusable logic

---

## 5. Users Table And Auth-Ready Backend Design

**Why this matters**

- Even before full auth, the backend should be ready for user-linked data.
- This helps us avoid painful migrations later.

**What we need**

- Add a `users` table
- Add `user_id` on catches
- Prepare the backend so auth can slot in cleanly later

**Likely backend work**

- Add a user model
- Add a relationship from catches to users
- Update queries so catch access can become user-scoped

**Database note**

- We likely do not need a separate linking table for users and catches
- A normal one-to-many relationship is enough for now:
  - one user
  - many catches

**Good outcome**

- We stay simple
- The app becomes ready for Supabase-backed authentication later

---

## 6. Photo Upload Infrastructure

**Why this is before object detection**

- AI image features need upload and storage foundations first.
- Photos also add standalone value, even without AI.

**What we need**

- Upload images
- Attach them to catches
- Store file references and basic metadata

**Likely backend work**

- Add photo model or attachment support
- Decide on storage strategy
- Support linking photos to a catch

**Likely frontend work**

- Add upload UI to catch creation or editing
- Add photo display to catch detail

**Good outcome**

- We unlock future AI work without coupling everything to it immediately


---

## 7. Supabase Authentication Integration

**Why this is not earlier**

- Auth is important, but not the main user value while the product is still private.
- Once users and user-linked data exist, auth becomes much cleaner to add.

**What we need**

- Use Supabase Auth for identity
- Keep our own domain `users` table in our backend database

**Recommended shape**

- Supabase manages sign-in and tokens
- Our backend verifies the token
- Our backend maps the Supabase user to our local `users` row
- Our domain data continues to use our own `user_id`

**Likely backend work**

- Token verification
- user lookup / auto-provision flow
- route protection

**Likely frontend work**

- login/logout UI
- auth state handling
- protected routes

**Good outcome**

- We avoid building risky auth logic from scratch
- We keep control of our actual app data model

---

## 8. Fish Detection And AI-Assisted Logging

**Why this is later**

- It is a very cool feature, but it depends on strong foundations:
  - photo uploads
  - structured catch data
  - a place to store confidence and AI suggestions

**What we need**

- Upload a fish photo
- Detect likely species or fish presence
- Let the user confirm or correct the suggestion

**Important product note**

- This should assist the user, not silently overwrite data

**Likely backend work**

- AI processing pipeline
- confidence storage
- suggested species / metadata extraction

**Likely frontend work**

- review UI for AI suggestions
- clear "accept / edit" flow

**Good outcome**

- A high-excitement feature that sits on top of a solid product core

---

## Frontend Collaboration Points

These are the places where we will likely work together again on the frontend while backend work progresses:

1. Catch form redesign
   - better technique inputs
   - improved validation UX
   - clearer structure for enriched and manual fields

2. Session UX
   - start session
   - active session indicators
   - end session flow
   - session summaries

3. Catch detail improvements
   - weather and environment display
   - photos
   - clearer separation between logged data and computed insights

4. Dashboard evolution
   - swap lightweight frontend analytics for backend analytics where it makes sense
   - keep the experience polished and easy to scan

5. Auth UX, when ready
   - login flow
   - protected routes
   - user-aware navigation

6. AI-assisted logging UX, later
   - image upload
   - suggestion review
   - confidence and override flows

