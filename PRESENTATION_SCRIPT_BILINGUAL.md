# TutorMetric Bilingual Presentation Script (16-Slide Main Deck + 5-Slide Appendix)

- **Deck:** `TutorMetric_Master_Presentation.pptx` (Slides 1–16 Main Presentation, Slides 17–21 Appendix)
- **Presenters:** Nilesh Mori (202301473, **English**, ~11 mins) & Pratik Chauhan (202301435, **Hindi**, ~11.5 mins)
- **Mentor:** Parul Gupta, DA-IICT Gandhinagar
- **Live Site:** `bmptutors.onrender.com`
- **Time Split:**
  - **5–7 mins (Slides 1–5):** Motivation, Platform Gaps, Why TeacherOn, Stakeholder Benefits & Solution Summary
  - **10–15 mins (Slides 6–10 + Live Browser):** Live Website Features & Demo (Directory, Compare Tutors, Fee AI, Bio Studio, Analytics)
  - **5 mins (Slides 11–16):** Key Findings, Challenges, Limitations, Learnings & Thank You

---

## PART 1: MOTIVATION, SOLUTION & BENEFITS (5–7 Minutes, Slides 1–5)

### Slide 01 — Title & Project Scope (~1 min)
**Speaker:** Nilesh Mori (English)

Good morning, professors and examiners. I am Nilesh Mori, presenting alongside Pratik Chauhan under Parul Gupta. Our project is TutorMetric. Most people assume tutoring sites are about listing hourly fees, yet the real problem runs deeper. Parents cannot tell which tutors are active, subjects appear under thousands of messy spellings, and no public guide exists to compare two educators fairly. We cleaned 107,673 Indian tutor profiles and 403,221 subject listings to build a better search, subject cleanup, and fair fee guide at `bmptutors.onrender.com`.

### Slide 02 — Problems on Existing Tutor Websites (~1.5 mins)
**Speaker:** Pratik Chauhan (Hindi)

सर, अब हम देखते हैं कि आज की मौजूदा ट्यूटर वेबसाइट्स जैसे TeacherOn, UrbanPro और Superprof में क्या कमियां हैं। स्क्रीन पर दाईं तरफ दो लाइव उदाहरण हैं। ऊपर TeacherOn का पेज है, जहाँ न तो एक्टिव टीचर्स का फिल्टर है, न तुलना करने का टूल है, और न ही फेयर फीस का कोई गाइड। नीचे UrbanPro का पेज है, जहाँ प्रोफाइल और फीस देखने से पहले लीड-कैप्चर फॉर्म भरना पड़ता है। और Superprof जैसी साइट्स ऑटोमेटेड एक्सेस को ही ब्लॉक कर देती हैं। इसकी वजह से पेरेंट्स को तीन दिक्कतें आती हैं: हमारे डेटा के 107,673 में से 30,990 इनएक्टिव अकाउंट्स सर्च में मिक्स रहते हैं, 21,956 गलत स्पेलिंग्स से मैच नहीं मिलता, और Class 10 Maths के रेट ₹200 से ₹2,000 प्रति घंटे तक दिखते हैं। नए ट्यूटर्स को भी सही फीस और अच्छा बायो लिखने में परेशानी होती है।

### Slide 03 — Why We Picked TeacherOn & What It Lacks (~1.5 mins)
**Speaker:** Nilesh Mori (English)

Why did we choose TeacherOn over portals like Superprof or UrbanPro? TeacherOn has no Cloudflare safety wall and no login gate. When we tested Superprof, it returned an HTTP 403 block. TeacherOn serves clean public pages across 38 Indian states and union territories with fees, experience, and subjects, and our mentor already had a master dataset from it. That made collecting 107,673 profiles practical. Comparing both screenshots side by side shows the gap: TeacherOn lacks active verification, clean subjects, comparison tools, and fee guides. TutorMetric adds all four.

### Slide 04 — How TutorMetric Helps Everyone (~1.5 mins)
**Speaker:** Pratik Chauhan (Hindi)

यह प्लेटफॉर्म तीन तरह के यूज़र्स की मदद करता है। पहला, पेरेंट्स और स्टूडेंट्स को सीधा फायदा है: वे सिर्फ 76,683 वेरिफाइड एक्टिव टीचर्स देख सकते हैं, ±20% के गाइड से फीस चेक कर सकते हैं, दो टीचर्स को साथ में कम्पेयर कर सकते हैं, और साफ सब्जेक्ट नामों से सर्च कर सकते हैं। दूसरा, प्राइवेट ट्यूटर्स को फायदा है: वे AI Fee Guide से सही प्रति घंटे का रेट जान सकते हैं, AI Bio Studio से बेहतर प्रोफाइल लिख सकते हैं, और ऑनलाइन पढ़ाकर छोटे शहर से भी मेट्रो स्टूडेंट्स तक पहुंच सकते हैं। तीसरा, ट्यूटरिंग कंपनियों को फायदा है: बंद अकाउंट्स हटाने से यूज़र का भरोसा बढ़ता है, 386 साफ सब्जेक्ट्स से सर्च बेहतर होती है, और वे देख सकते हैं कि किस राज्य में टीचर्स की कमी है।

### Slide 05 — Solution Summary (~45s)
**Speaker:** Nilesh Mori (English)

Before we switch to the live website, here is what we built in five parts: a 9-filter verified directory running in under 50 milliseconds, 386 clean subjects covering 403,221 entries, and three new tools. Those new tools are Side-by-Side Tutor Comparison, the AI Fee Predictor, and Gemini Bio Studio, alongside interactive India maps.

---

## PART 2: LIVE WEBSITE DEMONSTRATION (10–15 Minutes, Slides 6–10 + Browser)

### Slide 06 — Live Feature: 9-Filter Directory & Excel Export (~3 mins)
**Speaker:** Nilesh Mori (English)

Let me open `bmptutors.onrender.com` live. On the **Directory** tab, we see 107,673 tutors, 403,221 subject listings, an average rate of ₹864/hr, and 76,683 active educators. Using the nine filters on the left, I can pick a state like Gujarat, choose Mathematics from the Canonical Subject dropdown, and switch on **Active Only**. *(Note: the live dropdown shows 262 consolidated subjects for quick UI filtering from our 386-subject dictionary.)* Every filter runs in under 50 milliseconds on SQLite, and this Export button downloads the filtered list straight to Excel.

### Slide 07 — New Feature 1: Side-by-Side Tutor Comparison (~2.5 mins)
**Speaker:** Nilesh Mori (English)

Here is our **first new feature: Side-by-Side Tutor Comparison**. Normally, parents open five tabs to compare two teachers and lose track. On our site, I click **Compare Tutors** in the header and select two Mathematics tutors. In one screen, you see their hourly rates side by side, their years of experience, their degrees, whether they teach online or at home, and which subjects overlap.

### Slide 08 — New Feature 2: AI Fee Predictor (~3 mins)
**Speaker:** Pratik Chauhan (Hindi)

अब मैं आपको हमारा **दूसरा नया फीचर: AI Fee Predictor** लाइव दिखाता हूँ। हम **Fee AI** टैब पर चलते हैं। यहाँ टीचर या पेरेंट 7 आसान डिटेल्स डालते हैं, जैसे सब्जेक्ट, क्लास लेवल, शहर का टियर, अनुभव, ऑनलाइन या होम मोड, डिग्री और रोल। जैसे ही हम कैलकुलेट दबाते हैं, हमारा मॉडल तुरंत एक फेयर प्रति घंटे का रेट और ±₹370 का रेंज दिखाता है। नीचे आप महीने और साल की संभावित कमाई भी देख सकते हैं, और यह भी दिखता है कि डिग्री या अनुभव से फीस में कितना फर्क पड़ा।

### Slide 09 — New Feature 3: AI Bio Studio (~3 mins)
**Speaker:** Pratik Chauhan (Hindi)

अब चलते हैं हमारे **तीसरे नए फीचर: AI Bio Studio** पर। कई अच्छे टीचर्स के पास डिग्री और अनुभव होता है, पर वे अपना प्रोफाइल ठीक से लिख नहीं पाते। यहाँ हम टीचर का नाम, सब्जेक्ट, अनुभव और शहर डालते हैं। Gemini GenAI तुरंत दो अलग टोन में बायो बना देता है: एक पेरेंट्स के लिए जो भरोसे पर फोकस करता है, और दूसरा स्टूडेंट्स के लिए जो आसान पढ़ाई पर फोकस करता है। साथ में एक कैची हेडलाइन भी मिलती है। और अगर कभी Gemini API उपलब्ध न हो, तो हमारा ऑफलाइन टेम्पलेट बैकअप बिना रुके बायो तैयार कर देता है।

### Slide 10 — Live Feature: Interactive Maps & Analytics (~2 mins)
**Speaker:** Nilesh Mori (English)

Finally, let us click the **Analytics** tab. Instead of reading static spreadsheets, anyone can explore our live India state map, inspect the 74.1% Tier-3 town share, check how fees rise by school grade, and click through the STEM Venn diagram for Maths, Physics, and Chemistry.

---

## PART 3: KEY FINDINGS, CHALLENGES & CONCLUSION (5 Minutes, Slides 11–16)

### Slide 11 — Finding 1: Small Towns & Online Teaching Lead (~1 min)
**Speaker:** Nilesh Mori (English)

Back to the slides, three short takeaways stand out from our 107,673 profiles. First, 74.1% of tutors, or 79,820 teachers, work in Tier-3 small towns at an average of ₹823/hr, compared to just 12.7% in metro cities. Because 95.6% teach online, small-town teachers now serve students across India. Five states hold 54.4% of all tutors, led by Tamil Nadu with 16,806 and Kerala with 14,333.

### Slide 12 — Finding 2: Women Majority, PhD Premium & Specialists (~1 min)
**Speaker:** Pratik Chauhan (Hindi)

दूसरी बड़ी बात वर्कफोर्स और सब्जेक्ट स्पेशलाइजेशन के बारे में है। हमारे डेटा में 58.7% ट्यूटर्स महिलाएं हैं, जो खासकर भाषा और साइंस में आगे हैं, जबकि कोडिंग में पुरुष ज़्यादा हैं। क्वालिफिकेशन का सीधा असर फीस पर दिखता है: PhD होल्डर्स औसतन ₹1,179.5 प्रति घंटा लेते हैं, जो अंडरग्रेजुएट के ₹832 से 41.8% ज़्यादा है। और 47,417 Maths, Physics, Chemistry ट्यूटर्स में से सिर्फ 6.15%, यानी 2,917 टीचर्स ही तीनों सब्जेक्ट एक साथ पढ़ाते हैं।

### Slide 13 — Finding 3: Formulas Set a Range, Trust Sets the Price (~45s)
**Speaker:** Nilesh Mori (English)

Third, our Ridge model on 72,001 tutors explains 9.84% of fee variance with an average error of ₹370.67/hr. Experience adds about ₹18.40 per year and a metro city adds ₹199/hr, yet 90% of pricing comes from things no spreadsheet records: word-of-mouth trust, teaching patience, college pedigree, and past student results.

### Slide 14 — Challenges We Faced & Current Limits (~1 min)
**Speaker:** Pratik Chauhan (Hindi)

प्रोजेक्ट के दौरान चार मुख्य चुनौतियाँ रहीं। पहली, कई टीचर्स ने प्रति घंटे वाले बॉक्स में महीने की फीस लिख दी थी और 21,956 अलग स्पेलिंग्स बना दी थीं, जिन्हें साफ करने में सबसे ज़्यादा समय लगा। दूसरी, बिना इंटरनल लॉगिन डेटा के 30,990 इनएक्टिव अकाउंट्स की पहचान स्क्रैप्ड एक्टिविटी सिग्नल्स से करनी पड़ी। तीसरी, टीचिंग क्वालिटी और पेरेंट रिव्यू डेटा में नहीं हैं। चौथी, Render के फ्री सर्वर पर आइडल रहने के बाद कोल्ड स्टार्ट आता है, और API लिमिट खत्म होने पर Bio Studio ऑफलाइन टेम्पलेट यूज़ करता है।

### Slide 15 — What We Learned & What Comes Next (~45s)
**Speaker:** Nilesh Mori (English)

Our main engineering lesson is simple: cleaning 30,990 inactive profiles and 21,956 spellings mattered far more than model tuning, and splitting one big sheet into two SQLite tables cut storage by 64% while keeping queries under 50 milliseconds. Next, we plan to add parent review ratings, district-level maps inside states, and seasonal fee tracking.

### Slide 16 — Thank You & Q&A (~30s)
**Speaker:** Nilesh Mori (English) & Pratik Chauhan (Hindi)

**Nilesh:** Thank you, professors and examiners. We have added technical backup slides in the Appendix right after Slide 16 if you would like to inspect the schema, data cleanup, or charts.
**Pratik:** धन्यवाद सर और मैम। अब हम आपके सवालों के लिए तैयार हैं।

---

## APPENDIX QUICK-REFERENCE (Slides 17–21, After the 16-Page Presentation)

- **Appendix 1 (Slide 17 — Architecture & 3NF Database):** 6-step pipeline; `teachers` (`107,673` rows) + `teacher_subjects` (`403,221` rows), `64%` smaller, `<50 ms`.
- **Appendix 2 (Slide 18 — Subject Cleanup):** `21,956` -> `386` subjects across `Science (201,771)`, `Languages (76,297)`, `Coding (45,527)`, `Arts (40,672)`, `Commerce (21,806)`, `Misc/ECA (13,031)` + `All Subjects (4,117)`.
- **Appendix 3 (Slide 19 — India Map):** TN `16,806` (₹716), Kerala `14,333` (₹586), Maharashtra `9,547` (₹1,044), Karnataka `9,298` (₹907), Delhi `8,580` (₹1,028); Bihar `1,555`.
- **Appendix 4 (Slide 20 — City Tiers & Fee Ladder):** Tier-3 `79,820` (`74.1%`, ₹823), Tier-1 `13,622` (`12.7%`, ₹1,022), Tier-2 `12,963` (`12.0%`, ₹947); Median `₹650/hr`, Mean `₹864/hr`, `8.56%` at `₹2,000+/hr`.
- **Appendix 5 (Slide 21 — STEM Overlap & Ridge Model):** `47,417` PCM union, `2,917` (`6.15%`) all 3, `27,574` (`58.2%`) Maths only; Ridge on `72,001` tutors (`R² = 9.84%`, `MAE = ₹370.67/hr`, `RMSE = ₹501.23/hr`).
