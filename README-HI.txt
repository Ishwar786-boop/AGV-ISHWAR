AGV ISHWAR — MANPOWER MANAGER
=============================
यह Android-friendly installable web app (PWA) है। इसमें personnel/service profile, फोटो, posting history, promotions, awards/commendations, disciplinary record, training, qualifications, all-field search, status filter, Admin/Viewer access और individual Service Book का Print/Save as PDF शामिल है।

महत्वपूर्ण: ZIP वेब ऐप/PWA का source package है, Android APK नहीं। इसे HTTPS hosting और Supabase से जोड़ना होगा। कोई cloud account, database या hosting अपने-आप नहीं बना है।

ONLINE SETUP
1. https://supabase.com पर अपना project बनाएं।
2. Project Settings > API से Project URL और anon/public key लें। Service role key कभी भी browser code में न डालें।
3. Supabase SQL Editor में schema.sql की पूरी सामग्री चलाएं। यह employees table, role table, role helper function, access policies और private photo bucket तैयार करेगा।
4. index.html में SUPABASE_URL और SUPABASE_ANON_KEY के placeholders बदलें।
5. manpower-manager फ़ोल्डर को HTTPS static hosting (Netlify, Vercel या Cloudflare Pages) पर publish करें।
6. प्रकाशित URL Android Chrome में खोलें > मेनू > Add to Home screen / Install app.
7. ऐप से अपना पहला अकाउंट Create account करें और ईमेल सत्यापित करें (यदि confirmation चालू है)।
8. पहले अकाउंट को Admin बनाएं: Supabase Dashboard > SQL Editor में नीचे की query चलाएं (अपना login email डालें):

update public.user_profiles
set role='admin'
where user_id=(select id from auth.users where email='YOUR-ADMIN-EMAIL');

9. इसके बाद Supabase Authentication settings में public sign-ups बंद करें। इससे कोई भी अनजान व्यक्ति स्वयं अकाउंट नहीं बना सकेगा।

ADMIN / VIEWER ACCESS
- Admin: रिकॉर्ड देख सकता है, जोड़ सकता है, edit कर सकता है, फोटो अपलोड कर सकता है और CSV export कर सकता है।
- Viewer: सभी personnel records देख सकता है, search कर सकता है और individual profile PDF/print कर सकता है; जोड़ने/edit करने और CSV export की अनुमति नहीं है।
- नया व्यक्ति जोड़ने के लिए Supabase Dashboard > Authentication > Users में Invite user करें। वह अपने email/password से उसी ऐप URL पर login करेगा।
- नए user को default रूप से Viewer role मिलता है। Admin बनाना हो तो SQL Editor में चलाएं:
  update public.user_profiles set role='admin' where user_id=(select id from auth.users where email='USER-EMAIL');
- Viewer बनाना/वापस करना हो तो:
  update public.user_profiles set role='viewer' where user_id=(select id from auth.users where email='USER-EMAIL');
- ऐप का URL सभी authorized users को भेजा जा सकता है। हर व्यक्ति का अलग login रखें; एक password साझा न करें।
- Role restrictions केवल UI पर निर्भर नहीं हैं: employees table और photo storage पर Supabase Row Level Security policies भी लागू हैं।

SERVICE BOOK PDF
- किसी कर्मचारी की View प्रोफाइल खोलें और “Print / Save Service Book PDF” दबाएं।
- Browser print dialog में “Save as PDF” चुनें। मोबाइल पर print destination / Save as PDF विकल्प चुनें।
- PDF में उसी कर्मचारी के दर्ज fields और AGV ISHWAR branding शामिल होती है।

SEARCH & RECORDS
- ऊपर का search box कर्मचारी के सभी text fields में खोजता है: नाम, service number, rank, unit, current/previous posting, awards, disciplinary record, training, qualifications आदि।
- Posting history, promotion history, awards और disciplinary details को text area में हर घटना नई लाइन में लिखें। तारीख, स्थान/यूनिट और विवरण शामिल करें।
- यह starter app event history को profile के text fields में रखता है; अलग-अलग event rows/timeline अभी नहीं हैं।

PRIVACY & SECURITY — बहुत महत्वपूर्ण
- यह सामान्य personnel record management tool है; किसी सेना/सरकारी संगठन का आधिकारिक या अनुमोदित सिस्टम नहीं है।
- Classified, operationally sensitive, deployment-sensitive या राष्ट्रीय सुरक्षा से जुड़ी जानकारी इसमें न डालें। केवल वही गैर-संवेदनशील कर्मचारी जानकारी दर्ज करें जिसे रखने का वैध अधिकार और आवश्यकता हो।
- व्यक्तिगत फोटो, संपर्क, सेवा/अनुशासन रिकॉर्ड निजी डेटा हैं। मजबूत अलग-अलग passwords, सीमित access, नियमित backups और लागू privacy/data-retention नियमों का पालन करें।
- PDF/CSV export में निजी जानकारी बाहर जा सकती है; केवल भरोसेमंद अधिकृत लोगों से साझा करें।
- Production use से पहले organization की IT/security team से configuration और data protection review करवाएं।

DEMO MODE
Supabase credentials सेट न होने पर ऐप demo preview में खुलता है। Demo records केवल उसी खुले पेज की memory में रहते हैं और refresh पर मिट जाते हैं। Demo mode में Admin सुविधाओं का preview दिखता है; यह online database या वास्तविक login नहीं है।
