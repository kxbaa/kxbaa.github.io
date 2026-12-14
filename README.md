<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fiszki & Quiz – Angielski Zaawansowany</title>
    <!-- Ładowanie Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Czcionka Inter z Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>

    <style>
        /* Niestandardowe style dla animacji obrotu 3D fiszki */
        .perspective-1000 {
            perspective: 1000px;
        }
        .transform-style-3d {
            transform-style: preserve-3d;
        }
        .backface-hidden {
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
        }
        .rotate-y-180 {
            transform: rotateY(180deg);
        }
        
        /* Płynny pasek przewijania wewnątrz tylnej strony fiszki */
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: rgba(241, 245, 249, 0.5);
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: rgba(148, 163, 184, 0.5);
            border-radius: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: rgba(100, 116, 139, 0.8);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans min-h-screen flex flex-col selection:bg-indigo-100 selection:text-indigo-900">

    <!-- Nagłówek aplikacji i nawigacja -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3.5">
            <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
                <!-- Logo i pasek postępu -->
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-2.5">
                        <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center shadow-sm shadow-indigo-200">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
                                <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
                            </svg>
                        </div>
                        <div>
                            <h1 class="font-bold text-lg text-slate-900 leading-tight">VocabMaster</h1>
                            <p class="text-xs text-slate-500 font-medium">35 wyrażeń i zwrotów</p>
                        </div>
                    </div>

                    <!-- Licznik opanowanych na mobile -->
                    <div class="flex md:hidden items-center gap-2 bg-emerald-50 text-emerald-700 px-3 py-1.5 rounded-full text-xs font-semibold border border-emerald-200">
                        <span id="mobile-progress-text">0 / 35</span>
                    </div>
                </div>

                <!-- Przełącznik trybów -->
                <nav class="flex bg-slate-100 p-1 rounded-xl border border-slate-200/80" aria-label="Tryby nauki">
                    <button onclick="switchMode('flashcards')" id="tab-flashcards" class="flex-1 md:flex-none px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200 bg-white text-indigo-600 shadow-sm">
                        Fiszki
                    </button>
                    <button onclick="switchMode('quiz')" id="tab-quiz" class="flex-1 md:flex-none px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200 text-slate-600 hover:text-slate-900">
                        Quiz
                    </button>
                    <button onclick="switchMode('list')" id="tab-list" class="flex-1 md:flex-none px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200 text-slate-600 hover:text-slate-900">
                        Lista słówek
                    </button>
                </nav>

                <!-- Licznik opanowanych + Reset (Desktop) -->
                <div class="hidden md:flex items-center gap-3">
                    <div class="flex flex-col items-end">
                        <div class="text-xs font-semibold text-slate-600 mb-1">
                            Opanowane: <span id="desktop-progress-text" class="text-emerald-600 font-bold">0 / 35</span>
                        </div>
                        <div class="w-32 h-2 bg-slate-200 rounded-full overflow-hidden">
                            <div id="desktop-progress-bar" class="h-full bg-emerald-500 transition-all duration-500 rounded-full" style="width: 0%"></div>
                        </div>
                    </div>
                    <button onclick="openResetModal()" title="Resetuj postępy" class="p-2 text-slate-400 hover:text-rose-600 hover:bg-rose-50 rounded-lg transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path>
                            <path d="M3 3v5h5"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Główny obszar roboczy -->
    <main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8 flex flex-col">

        <!-- ==================== TRYB 1: FISZKI ==================== -->
        <section id="view-flashcards" class="flex-1 flex flex-col items-center justify-between">
            <!-- Górny pasek narzędzi fiszek -->
            <div class="w-full flex flex-wrap items-center justify-between gap-2 mb-4">
                <div class="flex items-center gap-2">
                    <span id="card-counter" class="text-sm font-bold text-slate-700 bg-white px-3.5 py-1.5 rounded-xl border border-slate-200 shadow-sm">
                        Karta 1 z 35
                    </span>
                    <button onclick="toggleFilterUnmastered()" id="btn-filter-unmastered" class="text-xs font-semibold px-3 py-1.5 rounded-xl border transition-all bg-white text-slate-600 border-slate-200 hover:bg-slate-50">
                        Tylko do nauki: WYŁ.
                    </button>
                </div>

                <div class="flex items-center gap-2">
                    <!-- Wybór akcentu lektora -->
                    <select id="voice-accent" aria-label="Akcent wymowy" class="text-xs font-semibold bg-white border border-slate-200 text-slate-700 rounded-xl px-2.5 py-1.5 shadow-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                        <option value="en-US">🇺🇸 US</option>
                        <option value="en-GB">🇬🇧 UK</option>
                    </select>

                    <button onclick="shuffleDeck()" class="flex items-center gap-1.5 text-xs font-semibold bg-white hover:bg-indigo-50 text-slate-700 hover:text-indigo-600 border border-slate-200 px-3 py-1.5 rounded-xl shadow-sm transition-colors">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="16 3 21 3 21 8"></polyline>
                            <line x1="4" y1="20" x2="21" y2="3"></line>
                            <polyline points="21 16 21 21 16 21"></polyline>
                            <line x1="15" y1="15" x2="21" y2="21"></line>
                            <line x1="4" y1="4" x2="9" y2="9"></line>
                        </svg>
                        Potasuj
                    </button>
                </div>
            </div>

            <!-- Kontener Fiszki 3D -->
            <div class="w-full flex-1 flex items-center justify-center my-2">
                <div id="flashcard-container" class="w-full h-[430px] sm:h-[460px] perspective-1000 cursor-pointer select-none" onclick="flipCard()">
                    <div id="flashcard-inner" class="relative w-full h-full transition-transform duration-500 transform-style-3d">
                        
                        <!-- PRZÓD FISZKI -->
                        <div class="absolute inset-0 w-full h-full backface-hidden bg-white rounded-3xl border border-slate-200/90 shadow-lg shadow-slate-200/50 p-6 sm:p-10 flex flex-col justify-between">
                            <div class="flex items-center justify-between">
                                <span id="front-status-badge" class="text-xs font-semibold px-3 py-1 rounded-full bg-amber-50 text-amber-700 border border-amber-200">
                                    Do nauki
                                </span>
                                <button onclick="event.stopPropagation(); speakCurrentTerm()" title="Odsłuchaj wymowę (A / S)" class="p-3 rounded-2xl bg-indigo-50 text-indigo-600 hover:bg-indigo-600 hover:text-white transition-all shadow-sm active:scale-95">
                                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                        <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                        <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                        <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
                                    </svg>
                                </button>
                            </div>

                            <div class="text-center my-auto px-2">
                                <p class="text-xs uppercase tracking-widest text-slate-400 font-semibold mb-3">Angielski</p>
                                <h2 id="front-term" class="text-3xl sm:text-4xl md:text-5xl font-extrabold text-slate-900 tracking-tight leading-tight">
                                    inscription
                                </h2>
                                <p id="front-phonetic" class="text-sm text-indigo-500 font-medium mt-3 hidden"></p>
                            </div>

                            <div class="text-center">
                                <span class="inline-flex items-center gap-1.5 text-xs font-medium text-slate-400 bg-slate-50 px-3.5 py-1.5 rounded-full border border-slate-100">
                                    Kliknij kartę lub naciśnij <kbd class="px-1.5 py-0.5 bg-white border border-slate-200 rounded text-[10px] font-bold text-slate-600">Spację</kbd>, aby odwrócić
                                </span>
                            </div>
                        </div>

                        <!-- TYŁ FISZKI -->
                        <div class="absolute inset-0 w-full h-full backface-hidden rotate-y-180 bg-white rounded-3xl border-2 border-indigo-100 shadow-xl shadow-indigo-100/40 p-6 sm:p-8 flex flex-col justify-between overflow-hidden">
                            <!-- Nagłówek rewersu -->
                            <div class="flex items-start justify-between gap-3 pb-3 border-b border-slate-100">
                                <div>
                                    <div class="flex items-center gap-2">
                                        <span id="back-term-small" class="text-sm font-bold text-indigo-600">inscription</span>
                                        <button onclick="event.stopPropagation(); speakCurrentTerm()" class="p-1.5 rounded-lg bg-indigo-50 text-indigo-600 hover:bg-indigo-100 transition-colors" title="Odsłuchaj hasło">
                                            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                                <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                                <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                            </svg>
                                        </button>
                                    </div>
                                    <h3 id="back-translation" class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-1 leading-snug">
                                        napis (wyryty lub wykuty), inskrypcja
                                    </h3>
                                </div>
                            </div>

                            <!-- Przewijana treść: przykłady i notatki -->
                            <div class="flex-1 overflow-y-auto custom-scrollbar pr-1 my-3 space-y-4 text-left" onclick="event.stopPropagation()">
                                <!-- Przykłady -->
                                <div>
                                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Przykłady użycia</h4>
                                    <ul id="back-examples" class="space-y-2.5">
                                        <!-- Wypełniane dynamicznie przez JS -->
                                    </ul>
                                </div>

                                <!-- Notatki / Kolokacje -->
                                <div id="back-notes-box" class="bg-amber-50/80 border border-amber-200/80 rounded-2xl p-3.5">
                                    <h4 class="text-xs font-bold uppercase tracking-wider text-amber-800 mb-1 flex items-center gap-1.5">
                                        <svg xmlns="http://www.w3.org/2000/svg" class="h-3.5 w-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                            <circle cx="12" cy="12" r="10"></circle>
                                            <line x1="12" y1="16" x2="12" y2="12"></line>
                                            <line x1="12" y1="8" x2="12.01" y2="8"></line>
                                        </svg>
                                        Uwagi i kolokacje
                                    </h4>
                                    <p id="back-notes" class="text-sm text-amber-950 leading-relaxed"></p>
                                </div>
                            </div>

                            <!-- Stopka rewersu -->
                            <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                                <span>Kliknij tło karty, aby wrócić</span>
                                <span id="back-phonetic-badge" class="font-mono text-slate-500"></span>
                            </div>
                        </div>

                    </div>
                </div>
            </div>

            <!-- Dolny panel sterowania fiszkami -->
            <div class="w-full mt-4 space-y-3">
                <div class="grid grid-cols-3 gap-2.5 sm:gap-4">
                    <button onclick="prevCard()" class="flex items-center justify-center gap-2 py-3.5 px-4 rounded-2xl bg-white hover:bg-slate-100 text-slate-700 font-semibold border border-slate-200 shadow-sm transition-all active:scale-98">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="15 18 9 12 15 6"></polyline>
                        </svg>
                        <span>Poprzednie</span>
                    </button>

                    <button id="btn-toggle-mastered" onclick="toggleMasteredCurrent()" class="flex items-center justify-center gap-2 py-3.5 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold shadow-sm shadow-emerald-200 transition-all active:scale-98">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="20 6 9 17 4 12"></polyline>
                        </svg>
                        <span id="btn-mastered-label">Opanowane</span>
                    </button>

                    <button onclick="nextCard()" class="flex items-center justify-center gap-2 py-3.5 px-4 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold shadow-sm shadow-indigo-200 transition-all active:scale-98">
                        <span>Następne</span>
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="9 18 15 12 9 6"></polyline>
                        </svg>
                    </button>
                </div>

                <!-- Podpowiedź skrótów na desktopie -->
                <p class="hidden sm:block text-center text-xs text-slate-400">
                    Skróty klawiszowe: <strong class="text-slate-500">← / →</strong> zmiana karty • <strong class="text-slate-500">Spacja</strong> obrót • <strong class="text-slate-500">A / S</strong> wymowa
                </p>
            </div>
        </section>

        <!-- ==================== TRYB 2: QUIZ ==================== -->
        <section id="view-quiz" class="hidden flex-1 flex flex-col">
            <!-- Ekran startowy / ustawienia quizu -->
            <div id="quiz-setup" class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 text-center my-auto">
                <div class="w-16 h-16 bg-indigo-50 text-indigo-600 rounded-2xl flex items-center justify-center mx-auto mb-5">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <circle cx="12" cy="12" r="10"></circle>
                        <path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"></path>
                        <line x1="12" y1="17" x2="12.01" y2="17"></line>
                    </svg>
                </div>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">Sprawdź swoją wiedzę</h2>
                <p class="text-slate-500 max-w-md mx-auto mb-8 text-sm sm:text-base">
                    Wybierz typ pytań i przetestuj znajomość słówek, tłumaczeń oraz ich użycia w zdaniach.
                </p>

                <div class="grid sm:grid-cols-3 gap-3 max-w-2xl mx-auto mb-8 text-left">
                    <label class="cursor-pointer">
                        <input type="radio" name="quizType" value="mixed" checked class="peer sr-only">
                        <div class="p-4 rounded-2xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                            <div class="font-bold text-slate-900 text-sm mb-1">Mieszany (Polecany)</div>
                            <div class="text-xs text-slate-500">Tłumaczenia EN→PL, PL→EN oraz uzupełnianie luk w zdaniach.</div>
                        </div>
                    </label>

                    <label class="cursor-pointer">
                        <input type="radio" name="quizType" value="translation" class="peer sr-only">
                        <div class="p-4 rounded-2xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                            <div class="font-bold text-slate-900 text-sm mb-1">Tłumaczenia</div>
                            <div class="text-xs text-slate-500">Dopasuj poprawne polskie znaczenie lub angielski zwrot.</div>
                        </div>
                    </label>

                    <label class="cursor-pointer">
                        <input type="radio" name="quizType" value="context" class="peer sr-only">
                        <div class="p-4 rounded-2xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                            <div class="font-bold text-slate-900 text-sm mb-1">Luki w zdaniach</div>
                            <div class="text-xs text-slate-500">Wybierz słowo pasujące do kontekstu przykładowego zdania.</div>
                        </div>
                    </label>
                </div>

                <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
                    <button onclick="startQuiz(10)" class="w-full sm:w-auto px-7 py-3.5 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold shadow-md shadow-indigo-200 transition-all">
                        Szybki Quiz (10 pytań)
                    </button>
                    <button onclick="startQuiz(35)" class="w-full sm:w-auto px-7 py-3.5 rounded-2xl bg-white hover:bg-slate-50 text-slate-700 font-bold border border-slate-200 transition-all">
                        Pełny Test (Wszystkie 35)
                    </button>
                </div>
            </div>

            <!-- Aktywny Quiz -->
            <div id="quiz-active" class="hidden flex-1 flex flex-col justify-between">
                <div>
                    <!-- Pasek postępu quizu -->
                    <div class="flex items-center justify-between mb-3">
                        <span id="quiz-progress-label" class="text-sm font-bold text-slate-700">Pytanie 1 / 10</span>
                        <span id="quiz-score-badge" class="text-sm font-bold text-emerald-700 bg-emerald-50 px-3 py-1 rounded-full border border-emerald-200">
                            Punkty: 0
                        </span>
                    </div>
                    <div class="w-full h-2.5 bg-slate-200 rounded-full overflow-hidden mb-6">
                        <div id="quiz-progress-bar" class="h-full bg-indigo-600 transition-all duration-300 rounded-full" style="width: 10%"></div>
                    </div>

                    <!-- Karta pytania -->
                    <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-8 mb-5">
                        <div class="flex items-center justify-between mb-3">
                            <span id="quiz-question-type" class="text-xs font-bold uppercase tracking-wider text-indigo-600 bg-indigo-50 px-3 py-1 rounded-full">
                                Przetłumacz na polski
                            </span>
                            <button id="quiz-speak-btn" onclick="speakQuizPrompt()" class="p-2 rounded-xl bg-slate-100 hover:bg-indigo-100 text-slate-600 hover:text-indigo-600 transition-colors" title="Odsłuchaj">
                                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                    <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                    <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                </svg>
                            </button>
                        </div>

                        <h3 id="quiz-question-text" class="text-xl sm:text-2xl font-extrabold text-slate-900 leading-snug">
                            Treść pytania
                        </h3>
                        <p id="quiz-question-hint" class="text-sm text-slate-500 mt-2 hidden"></p>
                    </div>

                    <!-- Opcje odpowiedzi (1 z 4) -->
                    <div id="quiz-options" class="grid sm:grid-cols-2 gap-3">
                        <!-- Generowane w JS -->
                    </div>
                </div>

                <!-- Feedback i przycisk "Dalej" -->
                <div id="quiz-feedback-area" class="hidden mt-6 p-4 rounded-2xl border flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <p id="quiz-feedback-title" class="font-bold text-base"></p>
                        <p id="quiz-feedback-detail" class="text-sm mt-0.5"></p>
                    </div>
                    <button onclick="nextQuizQuestion()" class="px-6 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm shrink-0 transition-all">
                        Następne pytanie →
                    </button>
                </div>
            </div>

            <!-- Podsumowanie Quizu -->
            <div id="quiz-summary" class="hidden bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 text-center my-auto">
                <div id="quiz-result-icon" class="w-16 h-16 bg-emerald-50 text-emerald-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path>
                        <polyline points="22 4 12 14.01 9 11.01"></polyline>
                    </svg>
                </div>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-1">Wynik Quizu</h2>
                <p id="quiz-final-score" class="text-4xl font-black text-indigo-600 my-3">8 / 10 (80%)</p>
                <p id="quiz-final-message" class="text-slate-500 text-sm sm:text-base mb-6">Świetna robota! Opanowałeś większość materiału.</p>

                <!-- Lista błędnych odpowiedzi do powtórki -->
                <div id="quiz-mistakes-container" class="hidden text-left max-w-xl mx-auto mb-8 bg-rose-50/60 border border-rose-200 rounded-2xl p-4">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-rose-700 mb-2.5">Słówka wymagające powtórki:</h4>
                    <ul id="quiz-mistakes-list" class="space-y-2 text-sm"></ul>
                </div>

                <div class="flex flex-wrap items-center justify-center gap-3">
                    <button id="btn-retry-mistakes" onclick="retryMistakesQuiz()" class="hidden px-6 py-3 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm transition-all">
                        Powtórz tylko błędne
                    </button>
                    <button onclick="resetQuizToSetup()" class="px-6 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-sm transition-all">
                        Nowy Quiz
                    </button>
                </div>
            </div>
        </section>

        <!-- ==================== TRYB 3: LISTA WSZYSTKICH SŁÓWEK ==================== -->
        <section id="view-list" class="hidden flex-1 flex flex-col">
            <!-- Pasek wyszukiwania i filtrów -->
            <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm mb-5 flex flex-col sm:flex-row gap-3">
                <div class="relative flex-1">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <circle cx="11" cy="11" r="8"></circle>
                        <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
                    </svg>
                    <input type="text" id="list-search" oninput="renderVocabList()" placeholder="Szukaj po angielsku lub po polsku..." class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500">
                </div>

                <div class="flex bg-slate-100 p-1 rounded-xl shrink-0">
                    <button onclick="setListFilter('all')" id="filter-all" class="px-3.5 py-1.5 rounded-lg text-xs font-bold bg-white text-indigo-600 shadow-sm transition-all">
                        Wszystkie (35)
                    </button>
                    <button onclick="setListFilter('learning')" id="filter-learning" class="px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition-all">
                        Do nauki
                    </button>
                    <button onclick="setListFilter('mastered')" id="filter-mastered" class="px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition-all">
                        Opanowane
                    </button>
                </div>
            </div>

            <!-- Lista kart -->
            <div id="vocab-list-container" class="space-y-4 pb-8">
                <!-- Wypełniane dynamicznie przez JS -->
            </div>
        </section>

    </main>

    <!-- Modal potwierdzenia resetu postępu -->
    <div id="reset-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-100">
            <h3 class="text-lg font-extrabold text-slate-900 mb-2">Zresetować postępy?</h3>
            <p class="text-sm text-slate-500 mb-6">
                Wszystkie słówka oznaczone jako „Opanowane” wrócą do puli „Do nauki”. Tej operacji nie można cofnąć.
            </p>
            <div class="flex justify-end gap-2.5">
                <button onclick="closeResetModal()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition-colors">
                    Anuluj
                </button>
                <button onclick="confirmResetProgress()" class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-rose-600 hover:bg-rose-700 text-white transition-colors">
                    Tak, resetuj
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * KOMPLETNA BAZA 35 UNIKALNYCH HASEŁ
         * Duplikaty (np. 'inscription' oraz 'tentative') zostały scalone,
         * łącząc ich tłumaczenia, przykłady oraz kolokacje.
         */
        const VOCAB_DATA = [
            {
                id: 1,
                term: "inscription",
                translation: "napis (wyryty lub wykuty w kamieniu, na ścianie lub medalu), inskrypcja",
                examples: [
                    { en: "The inscription on the stone was almost impossible to read.", pl: "Napis na kamieniu był prawie nieczytelny." },
                    { en: "There was a Latin inscription above the door.", pl: "Nad drzwiami znajdował się łaciński napis." },
                    { en: "The stone tablet bears a Greek inscription.", pl: "Kamienna tablica nosi grecką inskrypcję." }
                ],
                notes: "Kolokacje: ancient inscription (starożytny napis), carve an inscription (wyryć napis)."
            },
            {
                id: 2,
                term: "tentative",
                translation: "wstępny, niepewny, nieśmiały; ostrożny",
                examples: [
                    { en: "The two sides reached a tentative agreement.", pl: "Obie strony doszły do wstępnego porozumienia." },
                    { en: "He took a few tentative steps across the ice.", pl: "Postawił kilka ostrożnych kroków po lodzie." },
                    { en: "Researchers have reached a tentative conclusion based on early data.", pl: "Badacze doszli do wstępnego wniosku na podstawie wczesnych danych." }
                ],
                notes: "Kolokacje: tentative agreement (wstępne porozumienie), tentative plan (wstępny plan)."
            },
            {
                id: 3,
                term: "inference",
                translation: "wniosek (wyciągnięty na podstawie przesłanek), wnioskowanie",
                examples: [
                    { en: "We can make an inference from the data that sales are falling.", pl: "Z danych możemy wnioskować, że sprzedaż spada." }
                ],
                notes: "Czasownik: infer (wywnioskować). Kolokacja: make/draw an inference."
            },
            {
                id: 4,
                term: "caveat",
                translation: "zastrzeżenie, zastrzeżenie warunkowe",
                examples: [
                    { en: "I'll lend you the car, with one caveat: you must return it by six.", pl: "Pożyczę ci samochód, z jednym zastrzeżeniem: musisz go oddać do szóstej." }
                ],
                notes: "Wymowa: /ˈkæviæt/. Często używane w języku formalnym, prawniczym i biznesowym."
            },
            {
                id: 5,
                term: "that said",
                translation: "mimo to, niemniej jednak",
                examples: [
                    { en: "The hotel was expensive. That said, the service was excellent.", pl: "Hotel był drogi. Mimo to obsługa była doskonała." }
                ],
                notes: "Świetny łącznik zdań (linking phrase) wprowadzający kontrast lub zastrzeżenie do poprzedniej wypowiedzi."
            },
            {
                id: 6,
                term: "preliminary",
                translation: "wstępny, przygotowawczy",
                examples: [
                    { en: "The preliminary results look promising.", pl: "Wstępne wyniki wyglądają obiecująco." },
                    { en: "A preliminary report will be published next week.", pl: "Wstępny raport zostanie opublikowany w przyszłym tygodniu." }
                ],
                notes: "Kolokacje: preliminary results (wstępne wyniki), preliminary round (runda wstępna)."
            },
            {
                id: 7,
                term: "livelihoods",
                translation: "źródła utrzymania, środki do życia",
                examples: [
                    { en: "The drought threatens the livelihoods of local farmers.", pl: "Susza zagraża źródłom utrzymania miejscowych rolników." }
                ],
                notes: "Liczba pojedyncza: livelihood (sposób zarabiania na życie)."
            },
            {
                id: 8,
                term: "seaweed",
                translation: "wodorost, morszczyn (duże glony morskie)",
                examples: [
                    { en: "We saw piles of seaweed on the beach after the storm.", pl: "Po burzy zobaczyliśmy na plaży sterty wodorostów." }
                ],
                notes: "Rzeczownik zazwyczaj niepoliczalny."
            },
            {
                id: 9,
                term: "pond scum",
                translation: "zielony nalot na stawie; potocznie też: ktoś podły, szumowina",
                examples: [
                    { en: "The pond was covered in green pond scum.", pl: "Staw był pokryty zielonym nalotem." }
                ],
                notes: "W języku potocznym używane jako mocna obelga wobec bardzo nieuczciwej lub podłej osoby."
            },
            {
                id: 10,
                term: "algal bloom",
                translation: "zakwit glonów",
                examples: [
                    { en: "The algal bloom killed many fish in the lake.", pl: "Zakwit glonów zabił wiele ryb w jeziorze." }
                ],
                notes: "Zjawisko gwałtownego namnażania się glonów w zbiornikach wodnych (często toksyczne)."
            },
            {
                id: 11,
                term: "tremor",
                translation: "drżenie, dreszcz; lekkie wstrząsy (np. sejsmiczne)",
                examples: [
                    { en: "She felt a tremor of fear as the door slowly opened.", pl: "Poczuła dreszcz strachu, kiedy drzwi powoli się otworzyły." },
                    { en: "His hands shook with a slight tremor.", pl: "Jego dłonie lekko drżały." },
                    { en: "A small earth tremor was felt in the area last night.", pl: "Zeszłej nocy w okolicy odczuto niewielkie wstrząsy ziemi." }
                ],
                notes: "Przydatne połączenia: a tremor in one's voice (drżenie w głosie), an earth tremor (wstrząs sejsmiczny)."
            },
            {
                id: 12,
                term: "scared to death",
                translation: "śmiertelnie przestraszony, przerażony",
                examples: [
                    { en: "I was scared to death when I heard strange noises in the house.", pl: "Byłam śmiertelnie przerażona, kiedy usłyszałam dziwne dźwięki w domu." },
                    { en: "He is scared to death of flying.", pl: "Panicznie boi się latania." }
                ],
                notes: "Wyrażenie potoczne, bliskie znaczeniem do 'terrified'. Łączy się z przyimkiem 'of' (scared to death of something)."
            },
            {
                id: 13,
                term: "frightened out of one's wits",
                translation: "przerażony do granic, przestraszony tak, że traci się głowę",
                examples: [
                    { en: "The sudden bang frightened me out of my wits.", pl: "Nagły huk śmiertelnie mnie wystraszył." },
                    { en: "She was frightened out of her wits when she saw a shadow in the window.", pl: "Była śmiertelnie przerażona, kiedy zobaczyła cień w oknie." }
                ],
                notes: "Zaimek dzierżawczy zmienia się zależnie od osoby (my, his, her, their wits)."
            },
            {
                id: 14,
                term: "cool, calm and collected",
                translation: "opanowany, spokojny, panujący nad sobą",
                examples: [
                    { en: "Even during the emergency, she stayed cool, calm and collected.", pl: "Nawet w sytuacji awaryjnej zachowała zimną krew i spokój." },
                    { en: "He looked cool, calm and collected, although he was nervous inside.", pl: "Wyglądał na opanowanego i spokojnego, chociaż w środku był zdenerwowany." }
                ],
                notes: "Jest przeciwieństwem wyrażeń 'scared to death' oraz 'frightened out of one's wits'."
            },
            {
                id: 15,
                term: "sensible",
                translation: "rozsądny, praktyczny, z głową",
                examples: [
                    { en: "It’s sensible to save some money every month.", pl: "Rozsądnie jest co miesiąc odkładać trochę pieniędzy." },
                    { en: "She made a sensible decision to wait.", pl: "Podjęła rozsądną decyzję, żeby poczekać." },
                    { en: "Wear sensible shoes for the hike.", pl: "Załóż praktyczne buty na wędrówkę." }
                ],
                notes: "False friend! Sensible to nie „sensowny” (to: makes sense / meaningful) ani nie „wrażliwy” (to: sensitive)."
            },
            {
                id: 16,
                term: "trade-off",
                translation: "kompromis, coś za coś, wymiana jednej korzyści na inną",
                examples: [
                    { en: "There’s always a trade-off between quality and price.", pl: "Zawsze jest jakieś „coś za coś” między jakością a ceną." },
                    { en: "Living in the city means a trade-off: more opportunities but higher costs.", pl: "Mieszkanie w mieście oznacza kompromis: więcej możliwości, ale wyższe koszty." },
                    { en: "Faster production often comes at the trade-off of lower quality.", pl: "Szybsza produkcja często odbywa się kosztem niższej jakości." }
                ],
                notes: "Częsta konstrukcja: a trade-off between A and B."
            },
            {
                id: 17,
                term: "incinerate",
                translation: "spalać (np. odpady), spopielać",
                examples: [
                    { en: "The waste is incinerated at a high temperature.", pl: "Odpady są spalane w wysokiej temperaturze." },
                    { en: "Some cities incinerate rubbish instead of burying it.", pl: "Niektóre miasta spalają śmieci zamiast je składować." }
                ],
                notes: "Rodzina wyrazów: incinerator (spalarnia), incineration (spalanie)."
            },
            {
                id: 18,
                term: "carcinogenic",
                translation: "rakotwórczy",
                examples: [
                    { en: "Asbestos is a carcinogenic substance.", pl: "Azbest jest substancją rakotwórczą." },
                    { en: "Some chemicals released by burning plastic are carcinogenic.", pl: "Niektóre substancje uwalniane przy spalaniu plastiku są rakotwórcze." }
                ],
                notes: "Rzeczownik: carcinogen (czynnik rakotwórczy)."
            },
            {
                id: 19,
                term: "acidification",
                translation: "zakwaszenie, zakwaszanie",
                examples: [
                    { en: "Ocean acidification threatens coral reefs.", pl: "Zakwaszenie oceanów zagraża rafom koralowym." },
                    { en: "Acid rain causes the acidification of lakes and soil.", pl: "Kwaśne deszcze powodują zakwaszenie jezior i gleby." }
                ],
                notes: "Czasownik: acidify (zakwaszać)."
            },
            {
                id: 20,
                term: "exaggerate",
                translation: "wyolbrzymiać, przesadzać",
                examples: [
                    { en: "Don't exaggerate the problem; it’s not as bad as you think.", pl: "Nie wyolbrzymiaj problemu; nie jest tak źle, jak myślisz." },
                    { en: "He tends to exaggerate his achievements when talking to new people.", pl: "On ma tendencję do przesadzania ze swoimi osiągnięciami, gdy rozmawia z nowymi ludźmi." }
                ],
                notes: "Rzeczownik: exaggeration (przesada, wyolbrzymienie)."
            },
            {
                id: 21,
                term: "bypass",
                translation: "obejść, ominąć (np. przepis, przeszkodę); obwodnica",
                examples: [
                    { en: "We managed to bypass the heavy traffic by taking a side road.", pl: "Udało nam się ominąć duży ruch, skręcając w boczną drogę." },
                    { en: "They tried to bypass the security system, but the alarm went off.", pl: "Próbowali obejść system bezpieczeństwa, ale włączył się alarm." }
                ],
                notes: "Działa zarówno jako czasownik (ominąć), jak i rzeczownik (obwodnica drogi lub bajpas w medycynie)."
            },
            {
                id: 22,
                term: "preparedness",
                translation: "gotowość, przygotowanie (np. na wypadek kryzysu lub katastrofy)",
                examples: [
                    { en: "The city raised its emergency preparedness level ahead of the storm.", pl: "Miasto podniosło poziom gotowości na wypadek sytuacji kryzysowych przed nadchodzącą burzą." },
                    { en: "Good preparedness is essential for a successful expedition.", pl: "Dobre przygotowanie jest kluczowe dla udanej wyprawy." }
                ],
                notes: "Kolokacja: emergency preparedness (gotowość na sytuacje kryzysowe)."
            },
            {
                id: 23,
                term: "evacuee",
                translation: "ewakuowany, osoba ewakuowana",
                examples: [
                    { en: "The evacuees were provided with temporary shelter and food.", pl: "Ewakuowanym zapewniono tymczasowe schronienie i jedzenie." },
                    { en: "Volunteers helped the evacuees find their missing belongings.", pl: "Wolontariusze pomagali osobom ewakuowanym odnaleźć zgubione rzeczy." }
                ],
                notes: "Końcówka '-ee' oznacza osobę poddaną czynności (podobnie jak employee, trainee)."
            },
            {
                id: 24,
                term: "amid",
                translation: "pośród, w trakcie, wśród (w okolicznościach czegoś)",
                examples: [
                    { en: "The company launched the new product amid growing market uncertainty.", pl: "Firma wprowadziła nowy produkt w trakcie rosnącej niepewności na rynku." },
                    { en: "He stayed calm amid all the chaos.", pl: "Zachował spokój pośród całego tego chaosu." }
                ],
                notes: "Często spotykane w nagłówkach prasowych (np. amid fears, amid protests)."
            },
            {
                id: 25,
                term: "deed",
                translation: "czyn, uczynek (często dobry lub zły); akt własności",
                examples: [
                    { en: "A good deed never goes unnoticed.", pl: "Dobry uczynek nigdy nie pozostaje niezauważony." },
                    { en: "They signed the deed to their new house yesterday.", pl: "Podpisali wczoraj akt własności swojego nowego domu." }
                ],
                notes: "Powiedzenie: Deeds, not words (Czyny, nie słowa)."
            },
            {
                id: 26,
                term: "incinerator",
                translation: "spalarnia (np. odpadów), piec krematoryjny",
                examples: [
                    { en: "Medical waste is usually disposed of in a specialized incinerator.", pl: "Odpady medyczne są zazwyczaj utylizowane w specjalistycznej spalarni." },
                    { en: "The city built a new incinerator to reduce landfill space.", pl: "Miasto wybudowało nową spalarnię, aby ograniczyć miejsce na wysypiskach." }
                ],
                notes: "Powiązane z czasownikiem 'incinerate' (spalać)."
            },
            {
                id: 27,
                term: "debris",
                phonetic: "/dəˈbriː/",
                translation: "rumowisko, szczątki, gruzy, odpady",
                examples: [
                    { en: "Emergency workers searched through the debris for survivors.", pl: "Ratownicy przeszukiwali rumowisko w poszukiwaniu ocalałych." }
                ],
                notes: "Wymowa: /dəˈbriː/ (litera „s” na końcu jest niema). Rzeczownik niepoliczalny. Kolokacje: space debris (śmieci kosmiczne), clear the debris (usunąć gruzy)."
            },
            {
                id: 28,
                term: "excavation",
                translation: "wykopaliska, prace archeologiczne; wykop",
                examples: [
                    { en: "The excavation revealed an ancient Roman temple.", pl: "Wykopaliska ujawniły starożytną świątynię rzymską." }
                ],
                notes: "Kolokacje: archeological excavation (wykopaliska archeologiczne), under excavation (w trakcie wykopalisk)."
            },
            {
                id: 29,
                term: "to shed light on...",
                translation: "rzucić światło na... (wyjaśnić coś)",
                examples: [
                    { en: "New discovery may shed light on how the pyramids were built.", pl: "Nowe odkrycie może rzucić światło na to, jak zbudowano piramidy." }
                ],
                notes: "Kolokacje: shed some light on (rzucić nieco światła na), shed new light on (rzucić nowe światło na)."
            },
            {
                id: 30,
                term: "to challenge an assumption",
                translation: "podważyć założenie / zakwestionować przyjęty pogląd",
                examples: [
                    { en: "Recent genetic studies challenge the assumption about ancient migration patterns.", pl: "Niedawne badania genetyczne podważają założenie dotyczące starożytnych wzorców migracji." }
                ],
                notes: "Kolokacje: challenge the traditional view (podważyć tradycyjny pogląd)."
            },
            {
                id: 31,
                term: "contemporary account",
                translation: "relacja współczesna wydarzeniom (opisy z epoki)",
                examples: [
                    { en: "We have very few contemporary accounts of the battle.", pl: "Mamy bardzo mało relacji z epoki dotyczących tej bitwy." }
                ],
                notes: "Uwaga językowa: 'Contemporary' oznacza tu „współczesny opisywanym wydarzeniom” (z tamtego okresu), a nie dzisiejszy."
            },
            {
                id: 32,
                term: "to withstand the test of time",
                translation: "przetrwać próbę czasu",
                examples: [
                    { en: "Their architectural achievements have managed to withstand the test of time.", pl: "Ich osiągnięcia architektoniczne zdołały przetrwać próbę czasu." }
                ],
                notes: "Kolokacja: stand the test of time (częstsza, krótsza wersja tego samego zwrotu)."
            },
            {
                id: 33,
                term: "the evidence points to…",
                translation: "dowody wskazują na…",
                examples: [
                    { en: "All the evidence points to a sudden shift in climate as the cause of the decline.", pl: "Wszystkie dowody wskazują na nagłą zmianę klimatu jako przyczynę upadku." }
                ],
                notes: "Kontekst: Używane, gdy zbierane dowody lub poszlaki wyraźnie sugerują konkretny wniosek."
            },
            {
                id: 34,
                term: "the account is consistent with…",
                translation: "ta relacja / ten opis jest spójny z…",
                examples: [
                    { en: "The witness's account is consistent with the archaeological findings.", pl: "Relacja świadka jest spójna z odkryciami archeologicznymi." }
                ],
                notes: "Kontekst: Używane, gdy porównujemy czyjeś zeznanie, opis historyczny lub źródło pisane z innymi faktami lub dowodami materialnymi."
            },
            {
                id: 35,
                term: "a commonly repeated misconception",
                translation: "powszechnie powielany mit / błędne przekonanie",
                examples: [
                    { en: "It is a commonly repeated misconception that Vikings wore horned helmets.", pl: "Powszechnie powielanym mitem jest to, że Wikingowie nosili rogate hełmy." }
                ],
                notes: "Synonim: popular myth (popularny mit). Używane przy obalaniu fałszywych przekonań."
            }
        ];

        // ==================== STAN APLIKACJI ====================
        const STORAGE_KEY = 'vocab_master_pl_progress_v1';
        let masteredIds = new Set();
        let currentMode = 'flashcards';

        // Stan fiszek
        let deck = [...VOCAB_DATA];
        let currentIndex = 0;
        let isFlipped = false;
        let filterOnlyUnmastered = false;

        // Stan listy
        let listFilter = 'all';

        // Stan quizu
        let quizQuestions = [];
        let quizIndex = 0;
        let quizScore = 0;
        let quizAnswered = false;
        let quizMistakes = [];

        // ==================== INICJALIZACJA ====================
        window.onload = function () {
            loadProgress();
            updateGlobalProgressUI();
            renderFlashcard();
            renderVocabList();
            setupKeyboardShortcuts();
        };

        function loadProgress() {
            try {
                const saved = localStorage.getItem(STORAGE_KEY);
                if (saved) {
                    const parsed = JSON.parse(saved);
                    if (Array.isArray(parsed)) {
                        masteredIds = new Set(parsed);
                    }
                }
            } catch (e) {
                console.warn("Nie udało się wczytać postępów z localStorage:", e);
            }
        }

        function saveProgress() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify([...masteredIds]));
            } catch (e) {
                console.warn("Nie udało się zapisać postępów:", e);
            }
            updateGlobalProgressUI();
        }

        function updateGlobalProgressUI() {
            const total = VOCAB_DATA.length;
            const count = masteredIds.size;
            const pct = Math.round((count / total) * 100);

            document.getElementById('desktop-progress-text').textContent = `${count} / ${total}`;
            document.getElementById('mobile-progress-text').textContent = `${count} / ${total}`;
            document.getElementById('desktop-progress-bar').style.width = `${pct}%`;

            // Aktualizacja liczników na przyciskach filtrów w zakładce Lista
            document.getElementById('filter-all').textContent = `Wszystkie (${total})`;
            document.getElementById('filter-learning').textContent = `Do nauki (${total - count})`;
            document.getElementById('filter-mastered').textContent = `Opanowane (${count})`;
        }

        // ==================== NAWIGACJA MIĘDZY TRYBAMI ====================
        function switchMode(mode) {
            currentMode = mode;
            const modes = ['flashcards', 'quiz', 'list'];

            modes.forEach(m => {
                const view = document.getElementById(`view-${m}`);
                const tab = document.getElementById(`tab-${m}`);
                if (m === mode) {
                    view.classList.remove('hidden');
                    tab.classList.add('bg-white', 'text-indigo-600', 'shadow-sm');
                    tab.classList.remove('text-slate-600');
                } else {
                    view.classList.add('hidden');
                    tab.classList.remove('bg-white', 'text-indigo-600', 'shadow-sm');
                    tab.classList.add('text-slate-600');
                }
            });

            if (mode === 'flashcards') {
                rebuildDeck();
                renderFlashcard();
            } else if (mode === 'list') {
                renderVocabList();
            }
        }

        // ==================== WYMOWA (WEB SPEECH API) ====================
        function speakText(text) {
            if (!('speechSynthesis' in window)) return;
            window.speechSynthesis.cancel();

            // Oczyszczenie wielokropków dla naturalniejszej wymowy
            const cleanText = text.replace(/…|\.\.\./g, '').trim();
            const utterance = new SpeechSynthesisUtterance(cleanText);
            const accent = document.getElementById('voice-accent').value || 'en-US';
            utterance.lang = accent;
            utterance.rate = 0.92;

            // Próba dopasowania natywnego głosu
            const voices = window.speechSynthesis.getVoices();
            const preferredVoice = voices.find(v => v.lang === accent) || voices.find(v => v.lang.startsWith('en'));
            if (preferredVoice) {
                utterance.voice = preferredVoice;
            }

            window.speechSynthesis.speak(utterance);
        }

        function speakCurrentTerm() {
            if (deck.length === 0) return;
            speakText(deck[currentIndex].term);
        }

        // ==================== LOGIKA FISZEK ====================
        function rebuildDeck() {
            if (filterOnlyUnmastered) {
                const unmastered = VOCAB_DATA.filter(item => !masteredIds.has(item.id));
                deck = unmastered.length > 0 ? unmastered : [...VOCAB_DATA];
                if (unmastered.length === 0) {
                    filterOnlyUnmastered = false;
                    updateFilterUnmasteredBtn();
                }
            } else {
                deck = [...VOCAB_DATA];
            }
            if (currentIndex >= deck.length) {
                currentIndex = 0;
            }
        }

        function toggleFilterUnmastered() {
            const unmastered = VOCAB_DATA.filter(item => !masteredIds.has(item.id));
            if (!filterOnlyUnmastered && unmastered.length === 0) {
                // Wszystkie są już opanowane
                return;
            }
            filterOnlyUnmastered = !filterOnlyUnmastered;
            updateFilterUnmasteredBtn();
            currentIndex = 0;
            isFlipped = false;
            rebuildDeck();
            renderFlashcard();
        }

        function updateFilterUnmasteredBtn() {
            const btn = document.getElementById('btn-filter-unmastered');
            if (filterOnlyUnmastered) {
                btn.textContent = 'Tylko do nauki: WŁ.';
                btn.className = 'text-xs font-semibold px-3 py-1.5 rounded-xl border transition-all bg-indigo-600 text-white border-indigo-600 shadow-sm';
            } else {
                btn.textContent = 'Tylko do nauki: WYŁ.';
                btn.className = 'text-xs font-semibold px-3 py-1.5 rounded-xl border transition-all bg-white text-slate-600 border-slate-200 hover:bg-slate-50';
            }
        }

        function shuffleDeck() {
            for (let i = deck.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [deck[i], deck[j]] = [deck[j], deck[i]];
            }
            currentIndex = 0;
            isFlipped = false;
            renderFlashcard();
        }

        function flipCard() {
            isFlipped = !isFlipped;
            const inner = document.getElementById('flashcard-inner');
            if (isFlipped) {
                inner.classList.add('rotate-y-180');
            } else {
                inner.classList.remove('rotate-y-180');
            }
        }

        function nextCard() {
            isFlipped = false;
            currentIndex = (currentIndex + 1) % deck.length;
            renderFlashcard();
        }

        function prevCard() {
            isFlipped = false;
            currentIndex = (currentIndex - 1 + deck.length) % deck.length;
            renderFlashcard();
        }

        function toggleMasteredCurrent() {
            const item = deck[currentIndex];
            if (masteredIds.has(item.id)) {
                masteredIds.delete(item.id);
            } else {
                masteredIds.add(item.id);
            }
            saveProgress();

            if (filterOnlyUnmastered && masteredIds.has(item.id)) {
                rebuildDeck();
                isFlipped = false;
            }
            renderFlashcard();
        }

        function renderFlashcard() {
            const inner = document.getElementById('flashcard-inner');
            if (isFlipped) {
                inner.classList.add('rotate-y-180');
            } else {
                inner.classList.remove('rotate-y-180');
            }

            const item = deck[currentIndex];
            const isMastered = masteredIds.has(item.id);

            // Licznik kart
            document.getElementById('card-counter').textContent = `Karta ${currentIndex + 1} z ${deck.length}`;

            // Przód
            document.getElementById('front-term').textContent = item.term;
            const frontPhonetic = document.getElementById('front-phonetic');
            if (item.phonetic) {
                frontPhonetic.textContent = item.phonetic;
                frontPhonetic.classList.remove('hidden');
            } else {
                frontPhonetic.classList.add('hidden');
            }

            // Status na przodzie i przycisk opanowania
            const badge = document.getElementById('front-status-badge');
            const btnMastered = document.getElementById('btn-toggle-mastered');
            const btnMasteredLabel = document.getElementById('btn-mastered-label');

            if (isMastered) {
                badge.textContent = '✓ Opanowane';
                badge.className = 'text-xs font-semibold px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200';
                btnMastered.className = 'flex items-center justify-center gap-2 py-3.5 px-4 rounded-2xl bg-emerald-100 hover:bg-emerald-200 text-emerald-800 font-semibold border border-emerald-300 transition-all active:scale-98';
                btnMasteredLabel.textContent = 'Opanowane ✓';
            } else {
                badge.textContent = 'Do nauki';
                badge.className = 'text-xs font-semibold px-3 py-1 rounded-full bg-amber-50 text-amber-700 border border-amber-200';
                btnMastered.className = 'flex items-center justify-center gap-2 py-3.5 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold shadow-sm shadow-emerald-200 transition-all active:scale-98';
                btnMasteredLabel.textContent = 'Oznacz jako opanowane';
            }

            // Tył fiszki
            document.getElementById('back-term-small').textContent = item.term;
            document.getElementById('back-translation').textContent = item.translation;
            document.getElementById('back-phonetic-badge').textContent = item.phonetic || '';

            // Przykłady na tyle
            const examplesList = document.getElementById('back-examples');
            examplesList.innerHTML = item.examples.map(ex => `
                <li class="bg-slate-50 rounded-xl p-3 border border-slate-100">
                    <div class="flex items-start justify-between gap-2">
                        <p class="text-sm font-semibold text-slate-800 leading-snug">${ex.en}</p>
                        <button onclick="speakText('${ex.en.replace(/'/g, "\\'")}')" class="p-1 text-slate-400 hover:text-indigo-600 shrink-0" title="Odsłuchaj zdanie">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                            </svg>
                        </button>
                    </div>
                    <p class="text-xs text-slate-500 mt-1">${ex.pl}</p>
                </li>
            `).join('');

            // Notatki
            const notesBox = document.getElementById('back-notes-box');
            if (item.notes) {
                document.getElementById('back-notes').textContent = item.notes;
                notesBox.classList.remove('hidden');
            } else {
                notesBox.classList.add('hidden');
            }
        }

        // Skróty klawiszowe
        function setupKeyboardShortcuts() {
            document.addEventListener('keydown', (e) => {
                if (currentMode !== 'flashcards') return;
                if (document.activeElement.tagName === 'INPUT' || document.activeElement.tagName === 'SELECT') return;

                if (e.code === 'Space') {
                    e.preventDefault();
                    flipCard();
                } else if (e.code === 'ArrowRight') {
                    e.preventDefault();
                    nextCard();
                } else if (e.code === 'ArrowLeft') {
                    e.preventDefault();
                    prevCard();
                } else if (e.key.toLowerCase() === 'a' || e.key.toLowerCase() === 's') {
                    e.preventDefault();
                    speakCurrentTerm();
                }
            });
        }

        // ==================== LOGIKA QUIZU ====================
        function startQuiz(questionCount, customPool = null) {
            const quizType = document.querySelector('input[name="quizType"]:checked').value;
            const pool = customPool ? [...customPool] : [...VOCAB_DATA];
            
            // Tasowanie puli
            for (let i = pool.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [pool[i], pool[j]] = [pool[j], pool[i]];
            }

            const selectedItems = pool.slice(0, Math.min(questionCount, pool.length));
            quizQuestions = selectedItems.map(item => buildQuizQuestion(item, quizType));
            quizIndex = 0;
            quizScore = 0;
            quizMistakes = [];

            document.getElementById('quiz-setup').classList.add('hidden');
            document.getElementById('quiz-summary').classList.add('hidden');
            document.getElementById('quiz-active').classList.remove('hidden');

            renderQuizQuestion();
        }

        function buildQuizQuestion(item, mode) {
            let chosenType = mode;
            if (mode === 'mixed') {
                const types = ['en2pl', 'pl2en', 'context'];
                chosenType = types[Math.floor(Math.random() * types.length)];
            } else if (mode === 'translation') {
                chosenType = Math.random() < 0.5 ? 'en2pl' : 'pl2en';
            }

            // Przygotowanie 3 dystraktorów
            const distractors = VOCAB_DATA
                .filter(v => v.id !== item.id)
                .sort(() => 0.5 - Math.random())
                .slice(0, 3);

            if (chosenType === 'context') {
                // Próba stworzenia luki w zdaniu przykładowym
                const ex = item.examples[0];
                const coreWord = item.term.replace(/^to\s+/i, '').replace(/…|\.\.\./g, '').trim();
                const escaped = coreWord.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
                const regex = new RegExp(`(${escaped}\\w*)`, 'i');

                if (regex.test(ex.en)) {
                    const maskedSentence = ex.en.replace(regex, '________');
                    const options = [item, ...distractors]
                        .sort(() => 0.5 - Math.random())
                        .map(opt => ({
                            text: opt.term,
                            isCorrect: opt.id === item.id
                        }));

                    return {
                        item,
                        badge: 'Uzupełnij lukę w zdaniu',
                        prompt: maskedSentence,
                        hint: `Tłumaczenie zdania: „${ex.pl}”`,
                        speakable: ex.en,
                        options
                    };
                } else {
                    // Fallback do PL->EN, jeśli zwrot odmienia się nieregularnie (np. frightened me out of my wits)
                    chosenType = 'pl2en';
                }
            }

            if (chosenType === 'en2pl') {
                const options = [item, ...distractors]
                    .sort(() => 0.5 - Math.random())
                    .map(opt => ({
                        text: opt.translation,
                        isCorrect: opt.id === item.id
                    }));

                return {
                    item,
                    badge: 'Wybierz polskie znaczenie',
                    prompt: item.term,
                    hint: null,
                    speakable: item.term,
                    options
                };
            } else {
                const options = [item, ...distractors]
                    .sort(() => 0.5 - Math.random())
                    .map(opt => ({
                        text: opt.term,
                        isCorrect: opt.id === item.id
                    }));

                return {
                    item,
                    badge: 'Wybierz angielski odpowiednik',
                    prompt: item.translation,
                    hint: null,
                    speakable: null,
                    options
                };
            }
        }

        function renderQuizQuestion() {
            quizAnswered = false;
            const q = quizQuestions[quizIndex];
            const total = quizQuestions.length;

            document.getElementById('quiz-progress-label').textContent = `Pytanie ${quizIndex + 1} / ${total}`;
            document.getElementById('quiz-score-badge').textContent = `Punkty: ${quizScore}`;
            document.getElementById('quiz-progress-bar').style.width = `${((quizIndex + 1) / total) * 100}%`;

            document.getElementById('quiz-question-type').textContent = q.badge;
            document.getElementById('quiz-question-text').textContent = q.prompt;

            const hintEl = document.getElementById('quiz-question-hint');
            if (q.hint) {
                hintEl.textContent = q.hint;
                hintEl.classList.remove('hidden');
            } else {
                hintEl.classList.add('hidden');
            }

            const speakBtn = document.getElementById('quiz-speak-btn');
            if (q.speakable) {
                speakBtn.classList.remove('hidden');
            } else {
                speakBtn.classList.add('hidden');
            }

            document.getElementById('quiz-feedback-area').classList.add('hidden');

            const optionsContainer = document.getElementById('quiz-options');
            optionsContainer.innerHTML = q.options.map((opt, idx) => `
                <button onclick="selectQuizOption(${idx})" id="quiz-opt-${idx}" class="text-left p-4 sm:p-5 rounded-2xl bg-white border-2 border-slate-200 hover:border-indigo-400 hover:bg-indigo-50/30 font-semibold text-slate-800 text-sm sm:text-base transition-all shadow-xs">
                    <span class="inline-block w-6 h-6 rounded-lg bg-slate-100 text-slate-500 text-xs font-bold text-center leading-6 mr-2.5">
                        ${['A', 'B', 'C', 'D'][idx]}
                    </span>
                    ${opt.text}
                </button>
            `).join('');
        }

        function speakQuizPrompt() {
            const q = quizQuestions[quizIndex];
            if (q && q.speakable) {
                speakText(q.speakable);
            }
        }

        function selectQuizOption(selectedIdx) {
            if (quizAnswered) return;
            quizAnswered = true;

            const q = quizQuestions[quizIndex];
            const chosen = q.options[selectedIdx];
            const feedbackArea = document.getElementById('quiz-feedback-area');
            const feedbackTitle = document.getElementById('quiz-feedback-title');
            const feedbackDetail = document.getElementById('quiz-feedback-detail');

            q.options.forEach((opt, idx) => {
                const btn = document.getElementById(`quiz-opt-${idx}`);
                btn.disabled = true;
                btn.classList.remove('hover:border-indigo-400', 'hover:bg-indigo-50/30');

                if (opt.isCorrect) {
                    btn.classList.remove('border-slate-200', 'bg-white');
                    btn.classList.add('border-emerald-500', 'bg-emerald-50', 'text-emerald-900');
                } else if (idx === selectedIdx && !opt.isCorrect) {
                    btn.classList.remove('border-slate-200', 'bg-white');
                    btn.classList.add('border-rose-500', 'bg-rose-50', 'text-rose-900');
                } else {
                    btn.classList.add('opacity-50');
                }
            });

            if (chosen.isCorrect) {
                quizScore++;
                document.getElementById('quiz-score-badge').textContent = `Punkty: ${quizScore}`;
                feedbackArea.className = 'mt-6 p-4 rounded-2xl border border-emerald-200 bg-emerald-50 text-emerald-900 flex flex-col sm:flex-row sm:items-center justify-between gap-4';
                feedbackTitle.textContent = '✓ Świetnie! Poprawna odpowiedź.';
                feedbackDetail.textContent = `${q.item.term} — ${q.item.translation}`;
            } else {
                quizMistakes.push(q.item);
                feedbackArea.className = 'mt-6 p-4 rounded-2xl border border-rose-200 bg-rose-50 text-rose-900 flex flex-col sm:flex-row sm:items-center justify-between gap-4';
                feedbackTitle.textContent = '✗ Niestety, to błędna odpowiedź.';
                feedbackDetail.textContent = `Poprawnie: ${q.item.term} — ${q.item.translation}`;
            }

            // Odczytanie poprawnego angielskiego hasła dla utrwalenia
            speakText(q.item.term);
        }

        function nextQuizQuestion() {
            quizIndex++;
            if (quizIndex < quizQuestions.length) {
                renderQuizQuestion();
            } else {
                showQuizSummary();
            }
        }

        function showQuizSummary() {
            document.getElementById('quiz-active').classList.add('hidden');
            document.getElementById('quiz-summary').classList.remove('hidden');

            const total = quizQuestions.length;
            const pct = Math.round((quizScore / total) * 100);
            document.getElementById('quiz-final-score').textContent = `${quizScore} / ${total} (${pct}%)`;

            const msg = document.getElementById('quiz-final-message');
            if (pct === 100) {
                msg.textContent = 'Perfekcyjny wynik! Znasz te słówka bezbłędnie.';
            } else if (pct >= 75) {
                msg.textContent = 'Bardzo dobry wynik! Jeszcze chwila i opanujesz cały zestaw.';
            } else {
                msg.textContent = 'Dobry początek! Przejrzyj błędne odpowiedzi i spróbuj ponownie.';
            }

            const mistakesContainer = document.getElementById('quiz-mistakes-container');
            const mistakesList = document.getElementById('quiz-mistakes-list');
            const retryBtn = document.getElementById('btn-retry-mistakes');

            if (quizMistakes.length > 0) {
                mistakesContainer.classList.remove('hidden');
                retryBtn.classList.remove('hidden');
                mistakesList.innerHTML = quizMistakes.map(m => `
                    <li class="flex items-start justify-between gap-2 bg-white p-2.5 rounded-xl border border-rose-100">
                        <div>
                            <span class="font-bold text-slate-900">${m.term}</span>
                            <span class="text-slate-500"> – ${m.translation}</span>
                        </div>
                        <button onclick="speakText('${m.term.replace(/'/g, "\\'")}')" class="text-indigo-600 hover:text-indigo-800 text-xs font-bold shrink-0">
                            🔊 Odsłuchaj
                        </button>
                    </li>
                `).join('');
            } else {
                mistakesContainer.classList.add('hidden');
                retryBtn.classList.add('hidden');
            }
        }

        function retryMistakesQuiz() {
            if (quizMistakes.length > 0) {
                startQuiz(quizMistakes.length, quizMistakes);
            }
        }

        function resetQuizToSetup() {
            document.getElementById('quiz-active').classList.add('hidden');
            document.getElementById('quiz-summary').classList.add('hidden');
            document.getElementById('quiz-setup').classList.remove('hidden');
        }

        // ==================== LOGIKA LISTY SŁÓWEK ====================
        function setListFilter(filter) {
            listFilter = filter;
            ['all', 'learning', 'mastered'].forEach(f => {
                const btn = document.getElementById(`filter-${f}`);
                if (f === filter) {
                    btn.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold bg-white text-indigo-600 shadow-sm transition-all';
                } else {
                    btn.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-600 hover:text-slate-900 transition-all';
                }
            });
            renderVocabList();
        }

        function toggleMasteredFromList(id) {
            if (masteredIds.has(id)) {
                masteredIds.delete(id);
            } else {
                masteredIds.add(id);
            }
            saveProgress();
            renderVocabList();
        }

        function renderVocabList() {
            const query = (document.getElementById('list-search').value || '').toLowerCase().trim();
            const container = document.getElementById('vocab-list-container');

            const filtered = VOCAB_DATA.filter(item => {
                const isMastered = masteredIds.has(item.id);
                if (listFilter === 'mastered' && !isMastered) return false;
                if (listFilter === 'learning' && isMastered) return false;

                if (!query) return true;
                return (
                    item.term.toLowerCase().includes(query) ||
                    item.translation.toLowerCase().includes(query) ||
                    item.examples.some(e => e.en.toLowerCase().includes(query) || e.pl.toLowerCase().includes(query))
                );
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-500">
                        Nie znaleziono słówek spełniających kryteria wyszukiwania.
                    </div>
                `;
                return;
            }

            container.innerHTML = filtered.map(item => {
                const isMastered = masteredIds.has(item.id);
                return `
                    <article class="bg-white rounded-2xl border ${isMastered ? 'border-emerald-200 bg-emerald-50/10' : 'border-slate-200'} p-5 shadow-xs transition-all">
                        <div class="flex flex-col sm:flex-row sm:items-start justify-between gap-3 pb-3 border-b border-slate-100">
                            <div>
                                <div class="flex flex-wrap items-center gap-2">
                                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">${item.term}</h3>
                                    ${item.phonetic ? `<span class="text-xs font-mono text-indigo-600 bg-indigo-50 px-2 py-0.5 rounded-md">${item.phonetic}</span>` : ''}
                                    <button onclick="speakText('${item.term.replace(/'/g, "\\'")}')" class="p-1.5 rounded-lg bg-indigo-50 text-indigo-600 hover:bg-indigo-600 hover:text-white transition-colors" title="Odsłuchaj wymowę">
                                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                                            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                        </svg>
                                    </button>
                                </div>
                                <p class="text-base font-semibold text-indigo-700 mt-1">${item.translation}</p>
                            </div>

                            <button onclick="toggleMasteredFromList(${item.id})" class="self-start sm:self-center shrink-0 px-3.5 py-1.5 rounded-xl text-xs font-bold border transition-all ${
                                isMastered 
                                ? 'bg-emerald-100 text-emerald-800 border-emerald-300 hover:bg-emerald-200' 
                                : 'bg-slate-50 text-slate-600 border-slate-200 hover:bg-emerald-50 hover:text-emerald-700 hover:border-emerald-200'
                            }">
                                ${isMastered ? '✓ Opanowane' : 'Oznacz jako opanowane'}
                            </button>
                        </div>

                        <div class="mt-3 space-y-2">
                            ${item.examples.map(ex => `
                                <div class="flex items-start justify-between gap-2 text-sm bg-slate-50/80 p-2.5 rounded-xl">
                                    <div>
                                        <p class="font-medium text-slate-800">${ex.en}</p>
                                        <p class="text-xs text-slate-500 mt-0.5">${ex.pl}</p>
                                    </div>
                                    <button onclick="speakText('${ex.en.replace(/'/g, "\\'")}')" class="p-1 text-slate-400 hover:text-indigo-600 shrink-0" title="Odsłuchaj przykład">
                                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                                            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                                        </svg>
                                    </button>
                                </div>
                            `).join('')}
                        </div>

                        ${item.notes ? `
                            <div class="mt-3 text-xs text-amber-900 bg-amber-50/80 border border-amber-200/70 rounded-xl px-3 py-2">
                                <strong>Uwagi:</strong> ${item.notes}
                            </div>
                        ` : ''}
                    </article>
                `;
            }).join('');
        }

        // ==================== MODAL RESETU POSTĘPU ====================
        function openResetModal() {
            document.getElementById('reset-modal').classList.remove('hidden');
        }

        function closeResetModal() {
            document.getElementById('reset-modal').classList.add('hidden');
        }

        function confirmResetProgress() {
            masteredIds.clear();
            filterOnlyUnmastered = false;
            updateFilterUnmasteredBtn();
            saveProgress();
            rebuildDeck();
            renderFlashcard();
            renderVocabList();
            closeResetModal();
        }
    </script>
</body>
</html>
