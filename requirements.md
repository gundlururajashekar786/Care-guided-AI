# CareGuide AI — Requirements

## Challenge and problem
People looking for healthcare services may lack a single, accessible place to compare verified opening hours, doctor availability, consultation fees and booking options. The pilot will focus on a defined local area, with Secunderabad used as the prototype context.

## Intended users
Patients and caregivers, local healthcare facilities, and people who benefit from spoken information.

## Proposed solution
A responsive healthcare-service discovery platform with searchable hospital, clinic and pharmacy listings; a conversational directory assistant; spoken responses; and appointment requests.

## Current prototype scope
- `index.html` is a standalone responsive front end.
- Search and filter five explicitly fictional sample listings.
- Display sample areas, specialties, fees, hours and doctor placeholders.
- Preview an appointment request locally without submitting it.
- Answer limited directory questions using keyword rules, not a real AI model.
- Start and stop narration using browser speech synthesis when available.
- Show proposed pilot targets, clearly distinguished from actual results.
- No real medical advice, payments, booking integration, GPS or database.

## Future production requirements
1. Facility onboarding with explicit permission and listing verification.
2. Secure API and database, role-based access, audit trails and update history.
3. Real availability and booking integration with confirmation and cancellation.
4. Grounded AI assistant that only reports verified service information, provides sources and escalates uncertainty.
5. Local-language support, accessibility testing and low-bandwidth optimisation.
6. Consent, data minimisation, retention limits, security review and applicable legal/privacy compliance.
7. Clear emergency-service guidance and prohibition on diagnosis or treatment advice.

## Pilot evaluation targets (not achieved)
- At least 50 verified facilities in the pilot directory.
- 30% reduction in median time needed to find service information compared with baseline.
- At least 80% positive user satisfaction feedback.
- 100% of published listings reviewed before publication.

## Acceptance criteria for this demo
- Responsive at mobile widths.
- Search/filter returns matching sample listings.
- Appointment preview rejects missing names and past dates.
- Assistant replies to common directory questions.
- Narration can be stopped where speech synthesis is supported.
- Demo limitations remain prominent.
