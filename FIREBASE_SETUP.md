# Kuunganisha Firebase na FundiLink

Mwongozo huu unaunganisha usajili na kuingia kwa wateja na mafundi. Firebase Spark plan inaweza kuanza bila malipo ndani ya viwango vyake vya matumizi.

## 1. Tengeneza Firebase project
1. Fungua https://console.firebase.google.com/ kwenye simu.
2. Ingia kwa akaunti yako ya Google.
3. Bonyeza **Add project**, iite `FundiLink`, kisha malizia hatua za kuunda project.
4. Ndani ya project, bonyeza alama ya Web `</>` ili kusajili Web App. Ipe jina `FundiLink Website`.
5. Firebase itakuonyesha `firebaseConfig`. Nakili thamani zake zote; usibadilishe majina ya fields.

## 2. Washa Email/Password
1. Kwenye Firebase Console fungua **Build → Authentication**.
2. Bonyeza **Get started**.
3. Fungua **Sign-in method**.
4. Chagua **Email/Password**, washa chaguo la kwanza, kisha **Save**.

## 3. Tengeneza Firestore Database
1. Fungua **Build → Firestore Database**.
2. Bonyeza **Create database**.
3. Chagua eneo linalopatikana karibu na watumiaji wako (kwa mfano eneo la Afrika Mashariki kama limeorodheshwa; ukikosa, chagua eneo linalofaa na usibadilishe baadaye bila mpango).
4. Malizia kuunda database. Usichague test rules za wazi kwa matumizi ya umma.

## 4. Weka Web App config kwenye kurasa zote tatu\n\nWeka thamani zilezile za `firebaseConfig` kutoka Firebase Web App kwenye `auth.html`, `index.html` na `dashboard.html`. Usibadilishe majina ya fields.
1. Fungua faili `auth.html` kwenye GitHub.
2. Tafuta sehemu `const firebaseConfig = {`.
3. Badilisha thamani za mfano `WEKA_..._HAPA` kwa thamani ulizopewa na Firebase.
4. Hifadhi mabadiliko (Commit changes).

Firebase Web API key inayotumika kwenye tovuti si password ya siri ya server. Hata hivyo, usiweke service-account JSON, private keys au nenosiri la akaunti kwenye GitHub.

## 5. Weka Firestore Security Rules
1. Kwenye Firestore Database fungua kichupo cha **Rules**.
2. Nakili maudhui yote ya faili `firestore.rules` kutoka repository hii.
3. Bandika kwenye Rules editor na bonyeza **Publish**.

Rules hizi zinaweka taarifa za akaunti binafsi kwenye `users` (mmiliki pekee ndiye anayeweza kuzisoma), na kuruhusu wasifu wa mafundi kwenye `fundiProfiles` kusomwa na umma. Wasifu wa umma una jina, simu, mkoa na huduma pekee; hauna barua pepe. Mmiliki ndiye pekee anayeweza kuunda au kusasisha wasifu wake. Haziwapi watumiaji ruhusa ya kubadilisha role yao baada ya kujisajili.

## 6. Vipengele vipya vya MVP\n- `dashboard.html`: Fundi Passport, upatikanaji, portfolio ya picha kwa HTTPS links, maombi ya huduma, maoni yanayosubiri ukaguzi na taarifa za kampuni.\n- `index.html`: inaonyesha wasifu wa umma, upatikanaji na hadi picha tatu za portfolio.\n- Jukumu la `company` limeongezwa kwenye usajili.\n- `jobRequests` huonekana kwa watumiaji walioingia; maombi mapya yanaweza kutumwa na akaunti za wateja.\n- `reviews` huanza na hali `pending`; msimamizi lazima abadilishe `status` kuwa `approved` kupitia Firebase Console kabla ya kuonekana kwa umma.\n- Verified Fundi: msimamizi anaweza kuongeza `verificationStatus: "verified"` na `verificationNote: "..."` kwenye hati ya fundi ndani ya `fundiProfiles` kupitia Firebase Console baada ya ukaguzi. Tovuti itaonyesha badge pamoja na kile kilichokaguliwa. Usimpe mtu badge bila ukaguzi wa kweli. Rules haziruhusu fundi kujiwekea hali hiyo mwenyewe.\n\n## 7. Washa GitHub Pages domain
Kwenye Firebase Console → Authentication → Settings → Authorized domains, hakikisha domain ya tovuti yako ipo:
`hermanlasway.github.io`

## 8. Jaribu
1. Fungua https://hermanlasway.github.io/FundiLink/auth.html
2. Jisajili kwa email halisi unayoweza kufungua.
3. Jaribu akaunti ya mteja, kisha akaunti ya fundi kwa email tofauti.
4. Ingia tena kwa kila akaunti.

## Hali ya sasa
- `auth.html`: ukurasa wa kuingia na kujisajili umeandaliwa, ukiwa na Firebase Authentication na kuhifadhi wasifu Firestore.
- `firestore.rules`: sheria za kulinda wasifu binafsi, maombi, portfolio na maoni.
- Usajili wa fundi huandika wasifu wa binafsi kwenye `users` na nakala yenye taarifa chache kwenye `fundiProfiles` kwa batch moja.
- Muunganisho hauwezi kufanya kazi mpaka Web App config yako iingizwe, Authentication na Firestore viwashwe, na rules zichapishwe.
- Hakuna dashboard ya msimamizi bado; idhini ya maoni na Verified Fundi inahitaji ukaguzi wa msimamizi kupitia Firebase Console.\n- Portfolio hutumia viungo vya picha vya HTTPS; upload ya picha moja kwa moja haijaunganishwa bado.
