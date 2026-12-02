# Your Choice Selection — Revamp Copy

The replacement copy written for the 2 December 2026 revamp of the Your Choice Selection demo site. Applied to the live demo and verified page by page. Source: revamp-plan.md, Part C.

# Part C — Replacement copy

All copy below is original, written for this demo. US spelling is used to match the existing site voice. Keep the business name **Your Choice Selection** everywhere. Where a widget is named, that is the Elementor widget to edit.

## C1. Header — Customizer → Charifund Theme Options → Header Default

| Setting | Current | Replace with |
|---|---|---|
| Top bar text | "Are you ready to help them? Lets become a volunteer!" | "Compassionate home care and supported living — call us to talk about care for someone you love." |
| Top bar email | support@yourchoiceselections.com | israeloluwasegun57@gmail.com (link `mailto:israeloluwasegun57@gmail.com`) |
| Top bar phone | +2(305)-587-3407 | +234 806 959 9307 (link `tel:+2348069599307`) |
| Top bar socials | Facebook / Twitter / LinkedIn / Instagram, all "#" | Remove the icons (see E9) |
| "Call Us Now" number | (+01)-793-7938 | +234 806 959 9307 (link `tel:+2348069599307`) |
| Right button | "Reservations" → /contact-us/ | "Request Care" → /contact-us/ (same link) |

## C2. Footer — Customizer → Charifund Theme Options → Footer Default

| Setting | Current | Replace with |
|---|---|---|
| Footer text | "We believe it has the power to do amazing things together." | "Your Choice Selection provides compassionate home care and supported living — personal care, a real home, and support that fits each person." |
| Contacts — address | "455 West Orchard Street Kings Mountain, NC 280867" + Maps link | **Delete the address line and its Maps link.** |
| Contacts — email | support@yourchoiceselections.com | israeloluwasegun57@gmail.com (link `mailto:israeloluwasegun57@gmail.com`) |
| Contacts — phone | (none in footer contacts) | Add: +234 806 959 9307 (link `tel:+2348069599307`) |
| Terms / Privacy / Cookie links | All "#" | Privacy Policy → link to the new Privacy Policy page (see C8). Terms & Conditions and Cookie Settings → link to the same Privacy Policy page for now, or delete the two links (decision E10). |
| Newsletter title | "Subscribe to Our Newsletter" | Keep. |
| Newsletter text | "Regular inspections and feedback mechanisms" | "Care tips and news from Your Choice Selection, once in a while. No spam." |
| Newsletter form | [mc4wp_form id=170] | Keep only if a real mailing list is connected (decision E9). Otherwise remove the newsletter block. |
| Social icons | Facebook / Twitter / Instagram / Vimeo, all "#" | Remove the icons (see E9). |
| Copyright | "Copyright © {year} YourChoiceSelections All Rights Reserved. Designed By Branded" | **Keep as is.** |
| Sidebar (off-canvas) contacts | (+1) 253 556-7777 / example@support.com / "Narbethong Queensland 4725 Australia" | Phone: +234 806 959 9307. Email: israeloluwasegun57@gmail.com. Delete the address line and its Maps link. |

## C3. Homepage — page ID 8967 ("Home 20", live front page)

**Keep as is:** eyebrow "Compassionate Home Care"; H1 "Modern Supported Living With A Homely Feel"; subtext "Our supported living combines a beautiful home with personalized care and meaningful relationships to boost your confidence and independence"; button "About Our Care"; eyebrow "Your Trusted Care Partners"; H2 "Support And Assistance Provided To Senior Citizens To Enhance Their Life"; button "About Us"; eyebrow "Our Services"; H2 "Empowering Lives Through Care and Compassion"; eyebrow "Our Working Process"; H2 "Get Started in Just 3 Steps".

### C3a. Hero counter — DELETE
- **Current:** counter widget showing **285** next to the heading "Happy Residents".
- **Action:** delete the counter widget entirely. The number is invented. Do not replace it with another number.

### C3b. About intro quote — REPLACE
- **Current (heading widget):** "When you give to others, you're not just offering help; you're offering hope, dignity, and a chance for a better future. Be the reason someone believes in kindness again."
- **Replace with:** "Good care is not just help with daily tasks. It is respect, patience, and time — the things that let a person keep living life on their own terms."

### C3c. "Trust by 50k+" badge — DELETE
- **Current (image-box widget):** "Trust by 50k+ Clients and Organizations".
- **Action:** delete the widget. The claim is invented.

### C3d. Service cards — REPLACE the Latin description under each card
The card titles stay, except the three with inconsistent capitalisation (fixed below). Each description replaces "consetetur sadipscing elitr the sed arer diam nonumy eirmod tempor". Buttons stay "Read More".

1. **Medication Management** — "We help residents take the right medicine, at the right time, in the right way — with careful records and regular checks, so nothing is missed."
2. **Mail-Order Medication** — "Prescriptions ordered and delivered to the home, with refills tracked and organised — so residents never run out of the medicine they need."
3. **In-Home Primary Care (PCP) Services** — "A doctor and care team who come to the home, so residents get proper medical care without the stress of travelling to appointments."
4. **In-Home Telehealth Psychiatric Care** — "Private video appointments with a mental health professional, from the comfort of home — support for mood, memory, and everyday wellbeing."
5. **Room and Board** (fix title from "Room and board") — "A comfortable private room, home-cooked meals, and help with daily living — in a real home, shared with people who care."
6. **Referrals to Day Centers for Active Adults** (fix title from "referrals to day centers for Active Adults") — "We connect residents with local day programs full of activities, company, and purpose — and help arrange transport and schedules."
7. **Job Placement Support** (fix title from "Job Placement support") — "For adults who want to work, we help with finding roles, preparing for interviews, and settling into a job with the right support."

### C3e. Working process — RENAME the three steps and REPLACE their descriptions
- **Current:** Step 1 "Seniors Supported", Step 2 "Funds Raised for Care", Step 3 "Active Volunteers" — each with the Latin description. ("Funds Raised for Care" is charity language; it does not belong on a care site.)
- **Replace with:**
  1. **"Tell us what you need"** — "Call us or send a message. Tell us about yourself or your loved one, and what kind of help you are looking for. There is no charge for this first conversation."
  2. **"We plan care together"** — "We meet you, listen carefully, and build a care plan around the person's routines, health needs, and preferences — not a one-size-fits-all list."
  3. **"Care begins"** — "Your care team starts, and we check in regularly to make sure the plan still fits as needs change. Families are always part of the conversation."

### C3f. Testimonials — DELETE the slider, REPLACE the section
- **Current:** section "What our families Are Saying" with a `charifund-testimonials-widget` holding 3 identical slides: "Michel Smith / Cloth Store Inc." with a cut-off charity definition as the quote.
- **Action:** delete the testimonials widget. Do not write replacement quotes — there are no real testimonials, and invented ones would be dishonest.
- **Replace the section with** "Why families choose Your Choice Selection" (keep the same heading widget style; change the eyebrow from "client testimonials" to "Why choose us") and four promise cards (use icon-box widgets):
  1. **"Care that fits the person"** — "No two people need the same care. We build every plan around the individual — their health, their habits, and what matters to them."
  2. **"One team, one plan"** — "Medication, medical care, meals, and daily support all work from the same plan, so nothing falls through the cracks."
  3. **"Families kept in the loop"** — "We keep families informed and involved, with regular updates and an open line to the care team."
  4. **"A real home, not a facility"** — "Residents live in a comfortable, homely place with people who know them by name — not a ward, not a waiting room."

### C3g. Blog section — HIDE until real posts exist
- **Current:** "Our latest news & articles from the blog" (`charifund-blog-post-widget`), pulling the 7 demo posts.
- **Action:** hide this section for now. Show it again only after the 3 new posts in C7 are published. Do not let it display the demo posts.

## C4. About Us — page ID 780

**Keep as is:** image-box "We Assure to be Your Trusted Care Partners"; eyebrow "Premium Supported Living"; H2 "Your Partner In Care"; intro paragraph "we understand that finding the right home health care services can be a daunting task. That's why we're here to guide you every step of the way. Our team of dedicated professionals is committed to providing personalized, compassionate care that meets the unique needs of each individual."; icon-boxes "Personalized Support" ("Ensuring that you or your loved ones receive the perfect balance of assistance needed to maintain their independence and enjoy a comfortable life.") and "Dedicated Caregivers" ("Our experienced, highly trained staff are committed to providing exceptional, high quality care that you and your family can completely trust"); checklist "Tailored care plans designed around your unique daily needs" / "A safe, modern, and welcoming environment that feels like home" / "Rewarding community relationships that build confidence"; button "More About Us".

| Element | Current | Action |
|---|---|---|
| Phone icon-box | "+236 (456) 896 22" | Replace with **+234 806 959 9307** (link `tel:+2348069599307`). |
| Donation CTA (`charifund-donation-cta-widget`) | Subtitle "Discover Our Homes", title "Exceptional Supported Living & Home Care", button "Discover More" | Replace with: subtitle "A home, not a facility"; title "Ordinary houses, shared lives"; text "Our homes are ordinary houses in ordinary neighbourhoods — comfortable rooms, shared meals, and a garden to sit in. Residents live as part of a household, with support always close by."; button "See Our Services" (link to the Our Services section). |
| Team section | "Meet Our Volunteer Team members" + 4 fake members (Michel Fokluz, Arian Drobloas, Jara Klintof, Aiden Markram) with "Hello World" items | **Delete the whole section.** There is no real team to show. |
| FAQ accordion | 4 recipe questions with lorem-style answers | Replace with the real FAQ set in C6 (use any 4). |
| Testimonials | "Our valuable customer Awesome Feedback" + Michel Smith ×4 | **Delete the widget and the heading.** |
| Contact form widget | Subtitle "Start donating poor people", title "Send Us message For donation!" | **Delete the widget.** The Contact page already has a form. |
| Cause slider | 11× "Hello World" | **Delete the widget.** |

## C5. Contact Us — page ID 807

**Keep as is:** eyebrow "Get In Touch"; H1 "Contact Us"; intro paragraph "Have questions about finding the right care? We are just a message away. Reach out to discuss our supported living services, request a consultation, or learn how we can assist your family. Fill out the form below or call us directly, and our dedicated team will assist you promptly."

| Element | Current | Action |
|---|---|---|
| Location icon-box | "55 Main street, 2nd block, Melbourne, Australia" | **Delete the box.** No street address on the demo. |
| Phone icon-box | "+1 (615) 930 9730" and "+236 (456) 896 22" | Replace with a single line: **+234 806 959 9307** (link `tel:+2348069599307`). |
| Email icon-box | "sarena@yourchoiceselection.com" and "support@yourchoiceselections.com" | Replace with a single line: **israeloluwasegun57@gmail.com** (link `mailto:israeloluwasegun57@gmail.com`). |
| Socials icon-box | Icons with no links | Delete until real profiles exist (see E9). |
| Form widget title | "Fill Up The Form" | Replace with "Send us a message". |
| Form widget subtitle | "Your email address will not be published. Required fields are marked *" | Keep. |
| Form itself | Contact Form 7 "Contact Page From" (ID 815) | Keep the form. Fix the form's title typo in WP Admin → Contact → Contact Forms: "Contact Page From" → "Contact Page Form". Set its mail recipient to **israeloluwasegun57@gmail.com**. |

## C6. FAQ — page ID 795 (and the accordion on About, ID 780)

Replace all 4 recipe questions/answers in the `charifund-theme-accordion-widget` on both pages with real care questions. Use any 4–6 of these:

1. **"What is supported living?"** — "Supported living means living in a real home — your own room, shared living spaces, meals included — with care and support available whenever you need it. It is for adults who want independence but need a bit of help day to day."
2. **"Who is Your Choice Selection for?"** — "We support older adults and adults who need extra help with daily living, medication, or medical care — including people living with long-term conditions or recovering at home."
3. **"Can I visit before deciding?"** — "Yes. We encourage families to visit, meet the team, and see the home first. Call us or send a message and we will arrange a time that suits you."
4. **"What does the care include?"** — "It depends on the person. It can include help with medication, personal care, meals, medical appointments at home, and support getting out to day programs or work. Every resident has their own care plan."
5. **"How do we get started?"** — "Call us or fill in the appointment form. We will talk through what you need, meet you in person, and agree a care plan together before anything begins."
6. **"How much does it cost?"** — "Costs depend on the level of care and the room. Tell us what you need and we will give you a clear, written quote — no hidden charges."

Other changes on the FAQ page:

| Element | Current | Action |
|---|---|---|
| Accordion subtitle | "Start donating poor people" | Delete. |
| Accordion title | "Frequently Asked Questions" | Keep. |
| Donation CTA | Subtitle "We give child a gift of a education", title "Become a volunteer?", button "Contact Now" | Replace with: subtitle "Still have questions?"; title "Talk to us about care"; button "Contact Us" (link /contact-us/). |
| Team section | "Meet Our Volunteer Team members" + 4 fake members | **Delete the whole section.** |

## C7. Service pages — full replacement copy (7 pages)

Each page's current main text is borrowed from another organisation and must be **replaced in full, not edited**. Keep each page's "Schedule an Appointment" form, but change the form's email recipient to **israeloluwasegun57@gmail.com** (Elementor → form widget → Email → To). Paste the text into the page's text-editor widget, keeping the existing headings structure (intro, then "What this includes", "Who it's for", "How to get started").

### C7.1 Medication Management — ID 10653 (current: 1,034 words, borrowed health-site explainer)
**Intro:** "Taking several medicines every day is hard to keep track of — especially when doses, times, and prescriptions change. Our medication management service takes that worry away. We organise each resident's medicines, keep careful records, and make sure the right dose is taken at the right time, every time."
**What this includes:**
- "A clear, up-to-date list of every medicine, dose, and time."
- "Medicines stored safely and given on schedule."
- "Refills tracked so prescriptions never run out."
- "Changes from the doctor or pharmacist recorded straight away."
- "Regular checks with the care team and pharmacist."
**Who it's for:** "For anyone who takes regular medication and wants the peace of mind that it is being handled carefully — especially older adults and people with several prescriptions."
**How to get started:** "Tell us about the medicines involved when you get in touch, and we will include medication management in the care plan from day one."

### C7.2 Mail-Order Medication — ID 10722 (current: 637 words, names Essentia Health and Iowa)
**Intro:** "Going to the pharmacy should not be a chore — and for many of our residents, it is a trip they do not need to make. Our mail-order medication service has prescriptions filled and delivered straight to the home, with refills handled before they run out."
**What this includes:**
- "Prescriptions ordered on your behalf."
- "Delivery to the home, with tracking."
- "Refills monitored so nothing runs out."
- "Medicines that need refrigeration handled properly."
- "Any delivery problem followed up for you."
**Who it's for:** "For residents who take regular prescriptions and would rather have them arrive at the door than queue at a pharmacy."
**How to get started:** "Ask about mail-order medication when you arrange care, and we will set it up with your pharmacy and prescriber."

### C7.3 In-Home Primary Care (PCP) Services — ID 10729 (current: 410 words, names Johns Hopkins Medicine and their phone 410-288-6777)
**Intro:** "For many older adults, getting to a doctor's appointment is the hardest part of getting care. Our in-home primary care service brings the doctor to the resident instead. A physician and care team visit at home, so medical care happens where the person is most comfortable."
**What this includes:**
- "Regular check-ups at home."
- "Care for long-term conditions, without the travel."
- "Medication reviews with the doctor."
- "Coordination with specialists and hospitals when needed."
- "Support for family carers, with clear explanations."
**Who it's for:** "For older adults and people with limited mobility who find clinic visits difficult or tiring."
**How to get started:** "Call us to talk about in-home primary care. We will arrange an introductory visit and agree a plan with you and your doctor."

### C7.4 In-Home Telehealth Psychiatric Care — ID 10736 (current: 339 words, borrowed telehealth explainer)
**Intro:** "Mental health support should be as easy to reach as any other care. Through secure video appointments, residents can talk to a psychiatrist or mental health professional from their own room — no travel, no waiting room, no fuss."
**What this includes:**
- "Private video appointments with a licensed professional."
- "Support for low mood, anxiety, memory concerns, and more."
- "Medication reviews and adjustments."
- "Regular follow-ups, scheduled around the resident."
- "Family included when the resident wishes."
**Who it's for:** "For residents who would benefit from talking to a mental health professional but find clinic visits difficult."
**How to get started:** "Mention telehealth care when you get in touch, and we will arrange a first appointment and explain how it works."

### C7.5 Referrals to Day Centers for Active Adults — ID 10743 (current: 249 words, borrowed adult-day-care explainer)
**Intro:** "A good day makes a real difference. Our day center referrals connect residents with local programs full of activities, company, and purpose — and we take care of the practical side, so all the resident has to do is enjoy the day."
**What this includes:**
- "Local day programs matched to interests and abilities."
- "Activities, outings, and social time."
- "Transport and schedules arranged."
- "Health and personal care support while at the center."
- "Regular feedback to families."
**Who it's for:** "For active adults who enjoy company and structured days, and for families who want their loved one engaged while they rest."
**How to get started:** "Ask us about day centers when you arrange care — we will suggest programs and handle the referral."

### C7.6 Room and Board — ID 10750 (current: 263 words, borrowed board-and-care explainer)
**Intro:** "Our homes are real homes. Residents have a comfortable private room, share meals cooked in the house, and get help with the daily things — washing, dressing, moving around — from people who know them."
**What this includes:**
- "A private, furnished room in a shared home."
- "Three home-cooked meals a day, plus snacks."
- "Help with personal care and daily routines."
- "Shared living spaces and a garden."
- "Staff on hand around the clock."
**Who it's for:** "For adults who want a homely place to live with support close by, rather than a large facility."
**How to get started:** "Come and see a home for yourself — call us to arrange a visit and a meal with the residents."

### C7.7 Job Placement Support — ID 10757 (current: 250 words, names NHS training programs and Compass Associates — UK content)
**Intro:** "Work matters — it brings income, confidence, and a reason to get up in the morning. Our job placement support helps adults who want to work find the right role and settle into it, with support that stays in place as long as it is needed."
**What this includes:**
- "Help finding roles that match abilities and interests."
- "CV and interview preparation."
- "Support settling into a new job."
- "Liaison with employers about reasonable adjustments."
- "Ongoing check-ins once work has started."
**Who it's for:** "For adults in our care who want paid work and would benefit from a bit of extra support to get there."
**How to get started:** "Tell us about work goals when you get in touch, and we will include job placement support in the care plan."

## C8. Privacy Policy — new page (the footer links currently point to "#")

The published Privacy Policy is only a draft (ID 3, empty). Create the page from this short sample text (clearly a sample — have it reviewed before presenting it as final), slug `privacy-policy`, and link the footer Privacy Policy item to it. Delete or repoint the Terms & Conditions and Cookie Settings footer links (decision E10).

> **Privacy Policy — Your Choice Selection**
>
> Your Choice Selection respects your privacy. This page explains what information we collect through this website and how we use it.
>
> **What we collect.** When you fill in a form on this website — for example, to request an appointment or send a message — we collect the details you provide, such as your name, email address, and phone number. We also collect basic, anonymous information about how the website is used, so we can improve it.
>
> **How we use it.** We use your details only to respond to your enquiry and to arrange care. We do not sell your information to anyone, and we do not share it except where we are required to by law.
>
> **How long we keep it.** We keep enquiry details only as long as needed to respond and to keep a record of the conversation. You can ask us to delete your details at any time by emailing israeloluwasegun57@gmail.com.
>
> **Contact.** If you have any questions about this policy, email israeloluwasegun57@gmail.com.

## C9. Blog — 3 new posts (replace the 7 demo posts)

Delete all 7 demo posts (A3) and the demo categories (Charity, Donation, Education, Health, Volunteer). Create care categories instead: "Care guides", "For families", "Daily life". Publish these three posts (paste-ready, ~200–250 words each). Then un-hide the homepage blog section (C3g).

### Post 1 — "What is supported living?" (category: Care guides)
"Supported living is a simple idea: a person lives in a real home, with help available whenever it is needed. It is not a hospital, and it is not a care home in the old sense. Residents have their own room, share meals and living spaces, and get support with the things they find difficult — medication, personal care, getting out and about — while keeping as much independence as possible.
Each resident has a care plan built around them: their routines, their health, and what matters to them. Support workers are part of the household, not visitors in uniforms. Families stay involved, and the plan is reviewed regularly as needs change.
Supported living suits older adults and adults with long-term conditions who want a homely life with a safety net. If you are wondering whether it is right for someone you love, the best next step is a visit — come and see a home, meet the team, and ask anything."

### Post 2 — "How to choose home care for someone you love" (category: For families)
"Choosing care for a parent or relative is one of the harder decisions a family makes. A few questions help. First, what does the person actually need day to day — help with medication, personal care, meals, getting out? Write it down; it makes every conversation clearer.
Second, visit. A good home feels calm and lived-in, not clinical. Notice whether staff know residents by name, whether people look comfortable, and whether you are welcomed to ask anything.
Third, ask how care is planned and reviewed. There should be a written care plan, regular reviews, and a clear way for families to raise concerns.
Finally, trust what you see and hear. The right provider will not rush you. They will answer plainly, invite you back, and treat your loved one as a person first. If something feels off, keep looking — the right fit is worth the time."

### Post 3 — "What a good day looks like in supported living" (category: Daily life)
"A good day starts slowly: breakfast in the kitchen, medication sorted without fuss, and time to choose what the day holds. Some residents go to a day program; others stay home, garden, read, or chat with staff and housemates.
Lunch is cooked in the house and eaten together. In the afternoon there might be a walk, a video call with family, or a telehealth appointment from the resident's own room. Nothing is rushed. Support is there when it is needed and out of the way when it is not.
Evenings are quiet — supper, television or music, and time to wind down. Staff are on hand overnight, so nobody is alone with a worry.
It sounds ordinary, and that is the point. Good supported living is an ordinary life, with the right help in the background."

---

