<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Nawaqid al-Islam: Advanced Scholarly Edition</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #FBF9F7; color: #1F1B18; overflow-x: hidden; }
        .arabic { font-family: 'Amiri', serif; line-height: 2.4; text-align: right; }
        .serif { font-family: 'Playfair Display', serif; }
        .transition-all-400 { transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        .glass-header { background: rgba(255, 255, 255, 0.95); backdrop-filter: blur(16px); border-bottom: 1px solid #EBDCCB; }
        .content-card { box-shadow: 0 40px 80px -20px rgba(60, 45, 30, 0.12); }
        .no-scrollbar::-webkit-scrollbar { display: none; }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo } = React;

        const bookData = [
            {
                title: "Introduction & Nullifier 1: Shirk",
                arabic: "بِسْمِ اللهِ الرَّحْمَنِ الرَّحِيمِ. اعْلَمْ أَنَّ مِنْ أَعْظَمِ نَوَاقِضِ الإِسْلامِ عَشَرَةَ نَوَاقِضَ:\nالأَوَّلُ: الشِّرْكُ فِي عِبَادَةِ اللهِ وَحْدَهُ لا شَرِيكَ لَهُ.",
                phonics: "Bismillāhir-Rahmānir-Rahīm. I'lam anna min a'dhami nawāqidil-islāmi 'asharata nawāqid: Al-awwal: Al-shirku fī 'ibādatillāhi wahdahu lā sharīka lah.",
                english: "In the name of Allah, the Most Merciful. Know that among the greatest nullifiers of Islam are ten:\nThe First: Associating partners in the worship of Allah, who is alone without any partner.",
                scholarNote: "Sheikh 'Abd-ur Razzaq al-Badr explains that 'Nawaqid' is the plural of 'Naqid' (invalidators). Just as Wudu has invalidators, Islam has major actions that immediately sever a person's connection to the faith.",
                detailedSharh: [
                    "Definition: Shirk is the greatest injustice (Dhulm). It is to direct a right that belongs only to Allah (the Creator) to a created being (Makhluq).",
                    "Major vs Minor: This nullifier refers to Shirk al-Akbar (Major Shirk), which nullifies all previous good deeds and makes a person's blood and wealth impermissible if they persist in it.",
                    "Manifestations: It is not just bowing to an idol. It includes internal Shirk, like fearing a dead saint might harm you from the unseen, or external Shirk, like sacrificing (Dhabh) or making a vow (Nadhr) to other than Allah.",
                    "The Danger: A person who dies upon Shirk without repentance has no hope for Paradise according to the explicit text of the Quran."
                ],
                dalil: "Proof: 'Indeed, Allah does not forgive association with Him, but He forgives what is less than that for whom He wills.' (An-Nisa: 48)."
            },
            {
                title: "Nullifier 2: Setting up Intermediaries",
                arabic: "الثَّانِي: مَنْ جَعَلَ بَيْنَهُ وَبَيْنَ اللهِ وَسَائِطَ، يَدْعُوهُمْ، وَيَسْأَلُهُمُ الشَّفَاعَةَ، وَيَتَوَكَّلُ عَلَيْهِمْ، كَفَرَ إِجْمَاعًا.",
                phonics: "Al-thānī: Man ja'ala baynahu wa baynallāhi wasā'ita, yad'ūhum, wa yas'aluhumul-shafā'ata, wa yatawakkalu 'alayhim, kafara ijmā'an.",
                english: "The Second: Whoever sets up intermediaries between himself and Allah, calling upon them, asking them for intercession, and placing his trust in them, has disbelieved by consensus (Ijma').",
                scholarNote: "Sheikh al-Badr highlights that this was the exact Shirk of the pre-Islamic pagans (Jahiliyyah). They said: 'We only worship them so they may bring us closer to Allah.'",
                detailedSharh: [
                    "The Error: These people do not claim their 'intermediaries' (saints, angels, prophets) are creators. Rather, they treat Allah like a human king who needs a secretary to grant access.",
                    "True Intercession: Seeking intercession (Shafa'ah) is only valid if asked from Allah Himself (e.g., 'O Allah, allow the Prophet to intercede for me'). Asking the deceased directly is Shirk.",
                    "Tawakkul: Placing trust in a dead person to fulfill a need or remove a harm is a violation of the very essence of 'Iyyaka Na'budu wa Iyyaka Nasta'in'."
                ],
                dalil: "Proof: 'And they worship other than Allah that which neither harms them nor benefits them, and they say: These are our intercessors with Allah.' (Yunus: 18)."
            },
            {
                title: "Nullifier 3: Doubting Disbelief",
                arabic: "الثَّالِثُ: مَنْ لَمْ يُكَفِّرِ الْمُشْرِكِينَ، أَوْ شَكَّ فِي كُفْرِهِمْ، أَوْ صَحَّحَ مَذْهَبَهُمْ، كَفَرَ.",
                phonics: "Al-thālith: Man lam yukaffiril-mushrikīna, aw shakka fī kufrihim, aw sahhaha madhhabahum, kafar.",
                english: "The Third: Whoever does not declare the polytheists to be disbelievers, or doubts their disbelief, or considers their way to be correct, has disbelieved.",
                scholarNote: "Faith is not valid unless it includes 'Kufr bi-Taghut' (rejection of false gods). If you believe a polytheistic path is valid, you have not truly rejected it.",
                detailedSharh: [
                    "Application: This refers to those whom Allah and His Messenger have clearly defined as disbelievers (e.g., those who worship the Cross, the Fire, or Idols).",
                    "The Logic: To doubt their disbelief is to doubt the truth of the Quranic verses that negate their path. It is essentially calling the revelation a lie.",
                    "Correcting the Path: Thinking that all religions lead to God or that pluralism makes every faith 'valid' is a total nullification of the Testimony of Faith."
                ],
                dalil: "Proof: 'And whoever desires other than Islam as religion - never will it be accepted from him...' (Al-Imran: 85)."
            },
            {
                title: "Nullifier 4: Preferring Other Guidance",
                arabic: "الرَّابِعُ: مَنْ اعْتَقَدَ أَنَّ غَيْرَ هَدْيِ النَّبِيِّ صَلَّى اللهُ عَلَيْهِ وَسَلَّمَ أَكْمَلُ مِنْ هَدْيِهِ، أَوْ أَنَّ حُكْمَ غَيْرِهِ أَحْسَنُ مِنْ حُكْمِهِ... فَهُوَ كَافِرٌ.",
                phonics: "Al-rābi': Man i'taqada anna ghayra hadyin-nabiyyi... akmalu min hadyih, aw anna hukma ghayrihi ahsanu min hukmih...",
                english: "The Fourth: Whoever believes that a guidance other than that of the Prophet ﷺ is more perfect than his, or that the judgment of others is better than his... is a disbeliever.",
                scholarNote: "This includes those who prefer man-made secular laws over the Shari'ah of Allah, believing that modern systems are 'more civilized' or 'more efficient' for our time.",
                detailedSharh: [
                    "Categories: This applies if one believes: 1. Man-made law is better than Shari'ah. 2. Man-made law is equal to Shari'ah. 3. It is permissible to judge by man-made law even if Shari'ah is better.",
                    "Modern context: This nullifier guards the absolute perfection of the final revelation. To believe the Prophet's ﷺ way is 'outdated' is to insult the Wisdom of Allah."
                ],
                dalil: "Proof: 'But no, by your Lord, they will not [truly] believe until they make you judge concerning that over which they dispute...' (An-Nisa: 65)."
            },
            {
                title: "Nullifier 5: Hating the Revelation",
                arabic: "الْخَامِسُ: مَنْ أَبْغَضَ شَيْئًا مِمَّا جَاءَ بِهِ الرَّسُولُ صَلَّى اللهُ عَلَيْهِ وَسَلَّمَ وَلَوْ عَمِلَ بِهِ، كَفَرَ.",
                phonics: "Al-khāmisu: Man abghada shay'an mimmā jā'a bihir-rasūlu... wa law 'amila bih, kafar.",
                english: "The Fifth: Whoever hates anything that the Messenger ﷺ brought, even if he acts upon it, has disbelieved.",
                scholarNote: "Islam is 'Taslim' (Submission). Hate and submission cannot exist in the same heart simultaneously. One might find a duty heavy (like Jihad or Fasting), but hating its legitimacy is Kufr.",
                detailedSharh: [
                    "Psychological aspect: A Muslim might struggle with the implementation of a command due to weakness of will, but they must always honor and love the command itself as being from Allah.",
                    "Hypocrisy: Acting while hating is the hallmark of the Munafiqeen (Hypocrites) who used to pray with the Prophet ﷺ while despising the religion in their hearts."
                ],
                dalil: "Proof: 'That is because they disliked what Allah revealed, so He rendered worthless their deeds.' (Surah Muhammad: 9)."
            },
            {
                title: "Nullifier 6: Mocking the Religion",
                arabic: "السَّادِسُ: مَنْ اسْتَهْزَأَ بِشَيْءٍ مِنْ دِينِ الرَّسُولِ صَلَّى اللهُ عَلَيْهِ وَسَلَّمَ، أَوْ ثَوَابِهِ، أَوْ عِقَابِهِ، كَفَرَ.",
                phonics: "Al-sādisu: Man istahza'a bi-shay'in min dīnir-rasūl... aw thawābih, aw 'iqābih, kafar.",
                english: "The Sixth: Whoever mocks anything of the religion, its reward (Paradise), or its punishment (Hell), has disbelieved.",
                scholarNote: "The author notes that this applies whether the person was serious or just joking 'to pass the time on a journey.' Humor is no excuse for insulting the Creator.",
                detailedSharh: [
                    "The Danger of Memes: In the digital age, jokes about the beard, the Hijab, prayer, or the Sahabah fall under this category.",
                    "Veneration: Faith is built on the veneration (Ta'dheem) of Allah's symbols. Mockery is the opposite of veneration and therefore invalidates the presence of true faith."
                ],
                dalil: "Proof: 'Say, Is it Allah and His verses and His Messenger that you were mocking? Make no excuse; you have disbelieved after your belief.' (At-Tawbah: 65-66)."
            },
            {
                title: "Nullifier 7: Sorcery (Sihr)",
                arabic: "السَّابِعُ: السِّحْرُ، وَمِنْهُ الصَّرْفُ وَالْعَطْفُ، فَمَنْ فَعَلَهُ أَوْ رَضِيَ بِهِ كَفَرَ.",
                phonics: "Al-sābi'u: Al-sihr, wa minhu al-sarfu wal-'atf, fa man fa'alahu aw radiya bihi kafar.",
                english: "The Seventh: Sorcery (Magic). This includes 'sarf' (causing separation) and 'atf' (causing attraction). Whoever does it or is pleased with it has disbelieved.",
                scholarNote: "Magic involves seeking the help of the devils (Shayaateen) which is an act of Major Shirk. Being 'pleased' with magic results means you accept Shirk as a valid means.",
                detailedSharh: [
                    "Sarf: Magic used to break up a marriage or make friends hate each other.",
                    "Atf: Magic used to force someone to love or be attracted to another against their will.",
                    "Warning: Many people go to 'healers' who use talismans or unknown names; if these involve Jinn, it falls under this nullifier."
                ],
                dalil: "Proof: 'But the two [angels] do not teach anyone unless they say: We are only a trial, so do not disbelieve [by practicing magic].' (Al-Baqarah: 102)."
            },
            {
                title: "Nullifier 8: Aiding Enemies of Islam",
                arabic: "الثَّامِنُ: مُظَاهَرَةُ الْمُشْرِكِينَ وَمُعَاوَنَتُهُمْ عَلَى الْمُسْلِمِينَ.",
                phonics: "Al-thāminu: Mudhāharatul-mushrikīna wa mu'āwanatuhum 'alal-muslimīn.",
                english: "The Eighth: Supporting the polytheists and aiding them against the Muslims.",
                scholarNote: "This refers to aiding those who are fighting Islam, helping them to destroy the religion or the Muslim community (Ummah).",
                detailedSharh: [
                    "Mudhaharah: This is the 'heart-level' support or tactical alliance with an enemy to defeat Islam. It is distinct from 'Mudarah' (social diplomacy or trade), which is permissible.",
                    "The Bond: The bond of Islam is above all tribal or national bonds. Breaking this bond by helping an enemy crush the Muslims is a betrayal of the faith itself."
                ],
                dalil: "Proof: 'And whoever is an ally to them among you - then indeed, he is [one] of them.' (Al-Ma'idah: 51)."
            },
            {
                title: "Nullifier 9: Leaving the Shari'ah",
                arabic: "التَّاسِعُ: مَنْ اعْتَقَدَ أَنَّ بَعْضَ النَّاسِ يَسَعُهُ الْخُرُوجُ عَنْ شَرِيعَةِ مُحَمَّدٍ صَلَّى اللهُ عَلَيْهِ وَسَلَّمَ.",
                phonics: "Al-tāsi'u: Man i'taqada anna ba'dan-nāsi yasa'uhul-khurūju 'an sharī'ati Muhammad...",
                english: "The Ninth: Whoever believes that some people are permitted to leave the Shari'ah of Muhammad ﷺ.",
                scholarNote: "This refutes those who believe they have reached such a high state of 'spirituality' that the rules of Islam (like prayer) no longer apply to them.",
                detailedSharh: [
                    "The Difference: Musa (as) was sent to a specific people, so Khadir was not bound by his law. But Muhammad ﷺ was sent to all of mankind and the Jinn. No one is exempt.",
                    "Finality: To believe anyone can bypass the Prophet's ﷺ law is to deny his role as the final and universal Messenger."
                ],
                dalil: "Proof: 'And whoever desires other than Islam as religion - never will it be accepted from him...' (Al-Imran: 85)."
            },
            {
                title: "Nullifier 10: Absolute Indifference",
                arabic: "الْعَاشِرُ: الإِعْرَاضُ عَنْ دِينِ اللهِ تَعَالَى، لا يَتَعَلَّمُهُ وَلا يَعْمَلُ بِهِ.",
                phonics: "Al-'āshiru: Al-i'rādu 'an dīnillāhi ta'ālā, lā yata'allamuhu wa lā ya'malu bih.",
                english: "The Tenth: Turning away from the religion of Allah, neither learning it nor acting upon it.",
                scholarNote: "This refers to a person who is 'Muslim' in name only but has zero interest in knowing what Allah wants or how to pray. They are totally indifferent to the truth.",
                detailedSharh: [
                    "Total I'rad: This is not about a person who is lazy in some prayers, but a person who completely ignores the foundation of the religion and refuses to learn the basic Tawhid required to be a Muslim.",
                    "Retribution: Allah warns that those who turn away after being reminded are among the criminals who will face His punishment."
                ],
                dalil: "Proof: 'And who is more unjust than one who is reminded of the verses of his Lord, then he turns away from them? Indeed, We will take retribution from the criminals.' (As-Sajdah: 22)."
            }
        ];

        const quizQuestions = [
            { q: "What is the scholarly definition of 'Nawaqid'?", a: ["Builders of faith", "Invalidators or nullifiers", "History lessons", "Types of prayer"], c: 1, e: "Nawaqid means things that nullify or break the validity of one's Islam." },
            { q: "Is a person excused if they mock the religion as a joke?", a: ["Yes, if they didn't mean it", "No, mockery is Kufr regardless of intent", "Only if it's not the Quran", "Only if others laughed"], c: 1, e: "Surah At-Tawbah 65-66 explicitly says 'Make no excuse; you have disbelieved after your belief' regarding those who were joking." },
            { q: "Seeking intercession from a dead saint in their grave is:", a: ["A valid shortcut", "Recommended", "Major Shirk (Nullifier 2)", "Minor sin"], c: 2, e: "Intercession must be asked from Allah alone; asking the dead is the Shirk of the Jahiliyyah." },
            { q: "What does Nullifier 3 say about doubting the disbelief of clear polytheists?", a: ["It is a sign of mercy", "It is a nullifier of Islam", "It is a matter of opinion", "It is better to be safe"], c: 1, e: "Doubting their disbelief is effectively doubting the truth of the Quranic verses that define them as disbelievers." },
            { q: "Believing that modern secular laws are 'more civilized' than Shari'ah is:", a: ["Nullifier 4", "Progressive thinking", "Only a minor sin", "Permissible"], c: 0, e: "Believing any guidance is superior to that of the Prophet ﷺ is an act of disbelief." },
            { q: "Hating a part of the religion (like Hijab or Jihad) is:", a: ["Just a feeling", "Natural difficulty", "Nullifier 5", "Only a mistake"], c: 2, e: "Hating what Allah revealed renders deeds worthless and nullifies faith." },
            { q: "The 7th nullifier (Magic) includes 'Atf'. What is it?", a: ["Separating people", "Causing forced attraction/love", "Healing the sick", "Predicting the future"], c: 1, e: "Atf is magic used to force attraction or love through demonic means." },
            { q: "Nullifier 8 (Aiding Mushrikeen against Muslims) refers to:", a: ["Trade with non-Muslims", "Diplomacy", "Tactical support to crush Islam/Muslims", "Living in the West"], c: 2, e: "Aiding enemies to defeat the religion or its people is a nullifier." },
            { q: "Which nullifier refutes those who think they are 'above the law'?", a: ["Nullifier 1", "Nullifier 5", "Nullifier 9", "Nullifier 10"], c: 2, e: "Nullifier 9 states no one is exempt from the Shari'ah of Muhammad ﷺ." },
            { q: "What is the 10th Nullifier, 'Total Turning Away' (I'rad)?", a: ["Missing one Salah", "Absolute indifference to learning/acting on Tawhid", "Not memorizing Quran", "Traveling"], c: 1, e: "It refers to someone who has zero interest in the guidance of Allah." },
            { q: "Tawhid is not valid until a person does what?", a: ["Knows Arabic", "Rejects the Taghut and believes in Allah", "Travels to Makkah", "Becomes a scholar"], c: 1, e: "One must disbelieve in false gods (Kufr bi-Taghut) before belief in Allah is complete." },
            { q: "How many main nullifiers are listed in this text?", a: ["5", "10", "15", "20"], c: 1, e: "The text focuses on the ten most prominent and dangerous nullifiers." },
            { q: "What is the only state in which a person is excused for these acts?", a: ["Joking", "Extreme anger", "Life-threatening compulsion (Ikrah)", "Ignorance of the law"], c: 2, e: "Only under life-threatening force is one excused, provided the heart stays firm on Iman." },
            { q: "What happens to the previous good deeds of one who commits Major Shirk?", a: ["They stay the same", "They are halved", "They are rendered worthless", "They increase"], c: 2, e: "Major Shirk invalidates all previous good actions (Habt al-A'maal)." },
            { q: "What is the greatest sin mentioned in the book?", a: ["Murder", "Lying", "Shirk", "Theft"], c: 2, e: "Shirk is the greatest sin and the only one Allah will never forgive if one dies upon it." }
        ];

        function App() {
            const [page, setPage] = useState(0);
            const [mode, setMode] = useState('study'); 
            const [focus, setFocus] = useState(false);
            const [phonics, setPhonics] = useState(false);
            
            // Quiz Logic
            const [qIdx, setQIdx] = useState(0);
            const [score, setScore] = useState(0);
            const [ans, setAns] = useState(null);
            const [done, setDone] = useState(false);

            const handleAns = (i) => {
                if (ans !== null) return;
                setAns(i);
                if (i === quizQuestions[qIdx].c) setScore(score + 1);
            };

            const resetQuiz = () => { setQIdx(0); setScore(0); setAns(null); setDone(false); };

            return (
                <div className="min-h-screen flex flex-col">
                    {/* Header */}
                    <header className={`glass-header sticky top-0 z-50 px-5 py-4 flex items-center justify-between transition-all-400 ${focus ? '-translate-y-full opacity-0' : 'translate-y-0 opacity-100'}`}>
                        <div className="flex items-center gap-3">
                            <div className="bg-red-800 text-white w-10 h-10 rounded-2xl flex items-center justify-center font-black shadow-lg italic">N</div>
                            <div>
                                <h1 className="text-sm font-black text-[#3E2723] uppercase tracking-tighter">Nullifiers Master</h1>
                                <p className="text-[9px] text-stone-400 font-bold uppercase tracking-widest">Scholar Edition</p>
                            </div>
                        </div>
                        <div className="flex bg-stone-100 p-1 rounded-2xl border border-stone-200">
                            <button onClick={() => setMode('study')} className={`px-5 py-2 rounded-xl text-[10px] font-black uppercase transition-all ${mode === 'study' ? 'bg-white shadow-sm text-[#4A3728]' : 'text-stone-400'}`}>Learn</button>
                            <button onClick={() => setMode('quiz')} className={`px-5 py-2 rounded-xl text-[10px] font-black uppercase transition-all ${mode === 'quiz' ? 'bg-[#4A3728] text-white shadow-md' : 'text-stone-400'}`}>Test</button>
                        </div>
                    </header>

                    {/* Content */}
                    <main className="flex-1 max-w-2xl mx-auto w-full p-4 md:pt-10">
                        {mode === 'study' ? (
                            <div className="space-y-6 pb-40">
                                <div className="flex justify-between items-center px-2">
                                    <button onClick={() => setFocus(!focus)} className="text-[10px] font-black uppercase tracking-wider bg-white border border-stone-200 px-4 py-2 rounded-xl text-stone-400 hover:text-[#4A3728] transition-colors shadow-sm">
                                        {focus ? 'Restore Controls' : 'Focus Mode'}
                                    </button>
                                    <button onClick={() => setPhonics(!phonics)} className={`px-4 py-2 rounded-xl text-[10px] font-black uppercase border transition-all shadow-sm ${phonics ? 'bg-[#4A3728] text-white border-[#4A3728]' : 'bg-white text-stone-400 border-stone-200'}`}>
                                        Phonics
                                    </button>
                                </div>

                                <div className="bg-white rounded-[2.5rem] border border-stone-200 content-card p-8 md:p-14 relative transition-all-400 overflow-hidden">
                                    <div className="absolute top-0 left-0 w-full h-1.5 bg-red-800 opacity-20"></div>
                                    <div className="flex items-center gap-2 mb-10 opacity-60">
                                        <div className="w-1.5 h-4 bg-red-800 rounded-full"></div>
                                        <span className="text-[10px] font-black uppercase tracking-[0.2em]">{bookData[page].title}</span>
                                    </div>
                                    
                                    <div dir="rtl" className="mb-14">
                                        <p className="arabic text-3xl md:text-5xl text-[#1A1614] leading-[2.5] antialiased whitespace-pre-line tracking-tight">
                                            {bookData[page].arabic}
                                        </p>
                                    </div>

                                    {phonics && (
                                        <div className="bg-stone-50 p-6 rounded-3xl border border-dashed border-stone-200 mb-12 animate-in fade-in duration-500">
                                            <p className="text-[13px] text-stone-500 font-mono italic leading-relaxed">{bookData[page].phonics}</p>
                                        </div>
                                    )}

                                    <div className="space-y-12">
                                        <div className="relative border-l-4 border-red-800/10 pl-6">
                                            <p className="text-xl md:text-2xl text-[#5D4037] font-serif leading-relaxed italic pr-4 whitespace-pre-line relative z-10">
                                                "{bookData[page].english}"
                                            </p>
                                        </div>

                                        <div className="pt-12 border-t border-stone-100 space-y-10">
                                            <div className="space-y-4">
                                                <div className="flex items-center gap-3">
                                                    <span className="text-[10px] font-black uppercase tracking-widest text-stone-400">Scholar Summary</span>
                                                    <div className="flex-1 h-[1px] bg-stone-100"></div>
                                                </div>
                                                <p className="text-[15px] text-[#4A3728] leading-loose font-medium">{bookData[page].scholarNote}</p>
                                            </div>

                                            <div className="bg-[#FAF8F5] p-8 rounded-[2rem] border border-[#EBDCCB]/60 shadow-inner">
                                                <div className="flex items-center gap-2 mb-6">
                                                    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8D6E63" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4"/><path d="M12 8h.01"/></svg>
                                                    <h3 className="text-[11px] font-black uppercase tracking-wider text-[#8D6E63]">Detailed Points (Sharh)</h3>
                                                </div>
                                                <ul className="space-y-5">
                                                    {bookData[page].detailedSharh.map((point, idx) => (
                                                        <li key={idx} className="flex gap-4">
                                                            <div className="w-1.5 h-1.5 rounded-full bg-red-800 mt-2 shrink-0"></div>
                                                            <p className="text-[14px] text-[#795548] leading-relaxed">{point}</p>
                                                        </li>
                                                    ))}
                                                </ul>
                                                
                                                <div className="flex items-center gap-3 pt-8 mt-8 border-t border-[#EBDCCB]/40 text-[#8D6E63]">
                                                    <span className="text-[10px] font-black uppercase tracking-tighter shrink-0">Evidence:</span>
                                                    <p className="text-[11px] italic leading-relaxed">{bookData[page].dalil}</p>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        ) : (
                            <div className="animate-in fade-in duration-500 pb-32">
                                {!done ? (
                                    <div className="bg-white rounded-[2.5rem] border border-stone-200 shadow-2xl p-8 md:p-14">
                                        <div className="flex items-center justify-between mb-10">
                                            <span className="text-[11px] font-black uppercase text-stone-400 tracking-[0.2em]">Exam {qIdx + 1} / {quizQuestions.length}</span>
                                            <div className="bg-stone-50 text-stone-400 px-3 py-1 rounded-full text-[10px] font-black">Score: {score}</div>
                                        </div>
                                        
                                        <h2 className="text-2xl font-serif font-bold mb-12 text-[#2C241E] leading-relaxed">{quizQuestions[qIdx].q}</h2>
                                        
                                        <div className="grid grid-cols-1 gap-4">
                                            {quizQuestions[qIdx].a.map((opt, i) => (
                                                <button key={i} onClick={() => handleAns(i)} disabled={ans !== null} className={`w-full text-left p-6 rounded-2xl border-2 transition-all text-sm font-bold flex items-center gap-4 ${ans !== null ? i === quizQuestions[qIdx].c ? 'bg-emerald-50 border-emerald-500 text-emerald-800' : ans === i ? 'bg-red-50 border-red-500 text-red-800' : 'opacity-40 border-stone-100' : 'bg-white border-stone-100 hover:border-[#4A3728] hover:bg-stone-50 shadow-sm'}`}>
                                                    <span className={`w-8 h-8 rounded-full flex items-center justify-center text-[10px] shrink-0 font-black ${ans !== null && i === quizQuestions[qIdx].c ? 'bg-emerald-500 text-white' : 'bg-stone-100 text-stone-400'}`}>{String.fromCharCode(65 + i)}</span>
                                                    {opt}
                                                </button>
                                            ))}
                                        </div>

                                        {ans !== null && (
                                            <div className="mt-12 bg-stone-50 p-8 rounded-[2rem] border border-stone-200 animate-in slide-in-from-top-4 duration-500">
                                                <div className="flex items-center gap-2 mb-4">
                                                    <div className={`w-2.5 h-2.5 rounded-full ${ans === quizQuestions[qIdx].c ? 'bg-emerald-500' : 'bg-red-800'}`}></div>
                                                    <p className="text-[10px] font-black uppercase tracking-widest text-stone-400">{ans === quizQuestions[qIdx].c ? 'Correct Mastery' : 'Refinement Note'}</p>
                                                </div>
                                                <p className="text-[14px] text-[#5D4037] leading-relaxed mb-8 italic">"{quizQuestions[qIdx].e}"</p>
                                                <button onClick={() => { 
                                                    if (qIdx < quizQuestions.length - 1) { setQIdx(qIdx + 1); setAns(null); } 
                                                    else setDone(true);
                                                }} className="w-full py-5 bg-[#4A3728] text-white rounded-2xl text-[11px] font-black uppercase tracking-[0.2em] shadow-xl hover:bg-[#3E2723] active:scale-95 transition-all">
                                                    {qIdx === quizQuestions.length - 1 ? 'End Exam' : 'Continue'}
                                                </button>
                                            </div>
                                        )}
                                    </div>
                                ) : (
                                    <div className="text-center py-20 bg-white rounded-[3rem] border border-stone-200 shadow-2xl px-10">
                                        <h2 className="text-4xl font-black text-[#4A3728] mb-4 tracking-tighter">{Math.round((score/quizQuestions.length)*100)}%</h2>
                                        <p className="text-stone-400 text-[10px] mb-12 uppercase tracking-[0.4em] font-black italic">Knowledge Verified</p>
                                        <div className="flex flex-col gap-4 max-w-xs mx-auto">
                                            <button onClick={resetQuiz} className="w-full py-5 bg-[#4A3728] text-white rounded-2xl text-[10px] font-black uppercase tracking-widest shadow-xl transition-all">Restart Quiz</button>
                                            <button onClick={() => setMode('study')} className="w-full py-5 bg-white border-2 border-stone-200 text-[#4A3728] rounded-2xl text-[10px] font-black uppercase tracking-widest transition-all">Back to Library</button>
                                        </div>
                                    </div>
                                )}
                            </div>
                        )}
                    </main>

                    {/* Minimal Fix: Bottom Nav derived from mode and focus */}
                    {mode === 'study' && !focus && (
                        <footer className="fixed bottom-8 left-1/2 -translate-x-1/2 w-[92%] max-w-sm z-50 transition-all-400 animate-in fade-in slide-in-from-bottom-5">
                            <div className="bg-white/95 backdrop-blur-md border border-stone-200 p-4 rounded-3xl shadow-[0_30px_70px_-15px_rgba(74,55,40,0.35)] flex items-center justify-between">
                                <button
                                    onClick={() => setPage(Math.max(0, page - 1))}
                                    className="w-14 h-14 flex items-center justify-center rounded-2xl text-stone-400 hover:text-[#4A3728] hover:bg-stone-50 transition-all active:scale-90 disabled:opacity-30"
                                    disabled={page === 0}
                                >
                                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round">
                                        <path d="m15 18-6-6 6-6"/>
                                    </svg>
                                </button>

                                <div className="flex flex-col items-center">
                                    <div className="flex gap-1.5 mb-1.5">
                                        {bookData.map((_, i) => (
                                            <div
                                                key={i}
                                                className={`h-1.5 rounded-full transition-all duration-500 ${i === page ? 'w-6 bg-red-800' : 'w-1.5 bg-stone-200'}`}
                                            />
                                        ))}
                                    </div>
                                    <span className="text-[10px] font-black uppercase tracking-widest text-stone-400">
                                        Lesson {page + 1}
                                    </span>
                                </div>

                                <button
                                    onClick={() => setPage(Math.min(bookData.length - 1, page + 1))}
                                    className="w-14 h-14 flex items-center justify-center rounded-2xl bg-[#4A3728] text-white shadow-xl shadow-[#4A3728]/30 disabled:opacity-20 transition-all active:scale-90"
                                    disabled={page === bookData.length - 1}
                                >
                                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round">
                                        <path d="m9 18 6-6-6-6"/>
                                    </svg>
                                </button>
                            </div>
                        </footer>
                    )}

                    {/* Focus Mode Restore Button */}
                    {focus && mode === 'study' && (
                        <button 
                            onClick={() => setFocus(false)}
                            className="fixed bottom-8 right-8 w-12 h-12 bg-[#4A3728] text-white rounded-full flex items-center justify-center shadow-2xl animate-bounce z-50 transition-all active:scale-90"
                        >
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"><path d="M18 15l-6-6-6 6"/></svg>
                        </button>
                    )}
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>

