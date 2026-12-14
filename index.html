<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sismógrafo Tectónico: La Superinteligencia en la Era de la Singularidad</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tipografía Cartográfica / Técnica: Playfair Display, IBM Plex Sans & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600;700&family=Playfair+Display:ital,wght@0,700;0,800;1,700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- html2pdf para exportar el documento a PDF -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['"Playfair Display"', 'serif'],
                        sans: ['"IBM Plex Sans"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        basalt: '#111312',
                        basaltPanel: '#191C1A',
                        limestone: '#E7E5E0',
                        magma: '#F97316',
                        mineralTeal: '#14B8A6'
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #111312;
            color: #E7E5E0;
            overflow-x: hidden;
            background-image:
                repeating-linear-gradient(0deg, rgba(231, 229, 224, 0.03) 0px, rgba(231, 229, 224, 0.03) 1px, transparent 1px, transparent 32px),
                repeating-linear-gradient(90deg, rgba(231, 229, 224, 0.03) 0px, rgba(231, 229, 224, 0.03) 1px, transparent 1px, transparent 32px);
        }
        .tectonic-box {
            background-color: #191C1A;
            border: 1px solid rgba(231, 229, 224, 0.14);
            border-radius: 14px;
            transition: border-color 0.2s ease;
        }
        .tectonic-box:hover {
            border-color: rgba(249, 115, 22, 0.55);
        }
        .tectonic-btn {
            transition: transform 0.14s ease, filter 0.14s ease;
        }
        .tectonic-btn:active {
            transform: scale(0.97);
        }
        #seismo-canvas {
            width: 100%;
            height: 100%;
            display: block;
        }
    </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col selection:bg-magma selection:text-basalt">

    <!-- Notificación Toast Geológica (sin alert()) -->
    <div id="seismo-toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- ========================================================= -->
    <!-- CABECERA SISMÓGRAFO TECTÓNICO // EDICIÓN 12               -->
    <!-- ========================================================= -->
    <header class="sticky top-0 z-40 border-b border-limestone/15 bg-basalt/95 backdrop-blur-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
            <!-- Sello de Estación -->
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 rounded-lg bg-magma text-basalt font-mono font-bold text-xs flex items-center justify-center">
                    12
                </div>
                <div class="leading-tight">
                    <span class="font-display font-extrabold text-base sm:text-lg tracking-tight text-white block">SINGULARIDAD<span class="text-magma">.GEO12</span></span>
                    <span class="font-mono text-[10px] uppercase tracking-widest text-limestone/60">SISMÓGRAFO COGNITIVO // ASI</span>
                </div>
            </div>

            <!-- Selector de Estaciones -->
            <nav class="hidden md:flex items-center gap-1.5 bg-basaltPanel p-1 rounded-xl border border-limestone/15 font-mono text-xs">
                <button onclick="switchSeismoTab('sismografo')" id="stab12-sismografo" class="px-4 py-2 rounded-lg bg-magma text-basalt font-bold transition-all">
                    01. Falla & Concepto
                </button>
                <button onclick="switchSeismoTab('fuentes')" id="stab12-fuentes" class="px-4 py-2 rounded-lg text-limestone/75 hover:text-white transition-all">
                    02. Fuentes & PDF
                </button>
                <button onclick="switchSeismoTab('guion')" id="stab12-guion" class="px-4 py-2 rounded-lg text-limestone/75 hover:text-white transition-all">
                    03. Guion Avatar (2m)
                </button>
            </nav>

            <!-- Descarga Directa PDF -->
            <button onclick="exportSeismoPDF()" class="tectonic-btn px-3.5 py-2 rounded-lg bg-mineralTeal hover:bg-magma text-basalt font-mono text-xs font-bold uppercase flex items-center gap-1.5">
                <i data-lucide="file-down" class="w-4 h-4"></i>
                <span class="hidden sm:inline">Bajar .PDF</span>
                <span class="sm:hidden">PDF</span>
            </button>
        </div>

        <!-- Barra Móvil -->
        <div class="md:hidden grid grid-cols-3 border-t border-limestone/15 bg-basaltPanel font-mono text-[11px] font-bold text-center">
            <button onclick="switchSeismoTab('sismografo')" id="smtab12-sismografo" class="py-2.5 bg-magma text-basalt">01. Falla</button>
            <button onclick="switchSeismoTab('fuentes')" id="smtab12-fuentes" class="py-2.5 text-limestone/75">02. PDF</button>
            <button onclick="switchSeismoTab('guion')" id="smtab12-guion" class="py-2.5 text-limestone/75">03. 2 Min</button>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- CUERPO PRINCIPAL                                          -->
    <!-- ========================================================= -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 py-8">

        <!-- VISTA 1: SISMÓGRAFO DE RUPTURA COGNITIVA + CONCEPTO -->
        <section id="sview12-sismografo" class="space-y-6">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

                <!-- Panel Izquierdo: Concepto Central (7 cols) -->
                <div class="lg:col-span-7 tectonic-box p-6 sm:p-9 flex flex-col justify-between space-y-6">
                    <div class="space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded bg-magma/15 border border-magma/40 text-magma font-mono text-xs font-bold">
                            <span class="w-2 h-2 rounded-full bg-magma animate-ping"></span>
                            RUPTURA DE ESCALA COGNITIVA
                        </div>
                        <h1 class="font-display text-3xl sm:text-5xl font-extrabold leading-[1.06] text-white">
                            La Superinteligencia en la Era de la <span class="italic text-magma">Singularidad</span>
                        </h1>
                        <p class="text-limestone/90 text-sm sm:text-base leading-relaxed">
                            Imagina el instante exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede <strong class="text-white underline decoration-magma decoration-2">mejorarse a sí misma sin ayuda humana</strong>, creando una <strong class="text-mineralTeal">Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
                        </p>
                        <p class="text-limestone/75 text-sm leading-relaxed">
                            Según empresarios tecnológicos como <strong class="text-magma">Elon Musk</strong>, este avance ya ha llegado y está reconfigurando el mapa de la civilización humana.
                        </p>
                    </div>

                    <div class="flex flex-wrap gap-3 pt-2">
                        <button onclick="switchSeismoTab('fuentes')" class="tectonic-btn px-5 py-3 rounded-lg bg-magma text-basalt font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="book-open" class="w-4 h-4"></i>
                            <span>Fuentes y Documento .PDF</span>
                        </button>
                        <button onclick="switchSeismoTab('guion')" class="tectonic-btn px-5 py-3 rounded-lg bg-white/5 hover:bg-white/10 border border-limestone/20 text-white font-mono text-xs font-semibold uppercase flex items-center gap-2">
                            <i data-lucide="video" class="w-4 h-4 text-mineralTeal"></i>
                            <span>Guion Avatar (Máx. 2 Min)</span>
                        </button>
                    </div>
                </div>

                <!-- Panel Derecho: Sismógrafo en Tiempo Real en Canvas 2D (5 cols) -->
                <div class="lg:col-span-5 tectonic-box p-6 flex flex-col justify-between space-y-4">
                    <div class="flex items-center justify-between font-mono text-xs">
                        <span class="text-mineralTeal font-bold uppercase">SISMÓGRAFO DE SINGULARIDAD</span>
                        <span id="seismo-mag-badge" class="px-2.5 py-0.5 rounded bg-magma/20 text-magma border border-magma/40 font-bold">
                            MAGNITUD 8.4 // ASI
                        </span>
                    </div>

                    <div class="h-48 w-full rounded-xl bg-basalt border border-limestone/15 overflow-hidden relative">
                        <canvas id="seismo-canvas"></canvas>
                    </div>

                    <div class="space-y-2.5">
                        <div class="flex justify-between font-mono text-xs text-limestone/80">
                            <span>TENSIÓN DE AUTOMEJORA</span>
                            <span id="seismo-rate-label" class="text-magma font-bold">74% // Recursiva</span>
                        </div>
                        <input type="range" id="seismo-slider" min="10" max="100" value="74" class="w-full accent-magma cursor-pointer">
                        <p id="seismo-caption" class="text-xs text-limestone/80 leading-relaxed bg-basalt/80 p-3 rounded-lg border border-limestone/10">
                            Cada ciclo de automejora sin ayuda humana libera un salto exponencial de inteligencia, acercándonos a millones de veces la mente humana combinada.
                        </p>
                    </div>
                </div>

            </div>

            <!-- Tres Placas Conceptuales -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="tectonic-box p-6 space-y-3 border-l-4 border-l-limestone">
                    <div class="font-mono text-xs text-limestone/60 uppercase">ESTRATO 01 // TRANSICIÓN</div>
                    <h2 class="font-display text-xl font-bold text-white">Fin de la Simple Herramienta</h2>
                    <p class="text-xs sm:text-sm text-limestone/75 leading-relaxed">
                        La IA abandona su dependencia de programación humana manual para optimizar y rediseñar su propio código fuente de forma autónoma.
                    </p>
                </div>

                <div class="tectonic-box p-6 space-y-3 border-l-4 border-l-magma">
                    <div class="font-mono text-xs text-magma uppercase">ESTRATO 02 // ESCALA 10⁶×</div>
                    <h2 class="font-display text-xl font-bold text-white">Superinteligencia Total</h2>
                    <p class="text-xs sm:text-sm text-limestone/75 leading-relaxed">
                        Una mente millones de veces más lista que todas las mentes de la Tierra juntas, capaz de transformar la ciencia, la medicina y la sociedad.
                    </p>
                </div>

                <div class="tectonic-box p-6 space-y-3 border-l-4 border-l-mineralTeal">
                    <div class="font-mono text-xs text-mineralTeal uppercase">ESTRATO 03 // ACTUALIDAD</div>
                    <h2 class="font-display text-xl font-bold text-white">Advertencia de Elon Musk</h2>
                    <p class="text-xs sm:text-sm text-limestone/75 leading-relaxed">
                        Empresarios tecnológicos como Elon Musk señalan que este avance ya ha llegado, impulsado por el cómputo masivo y el razonamiento autónomo.
                    </p>
                </div>
            </div>
        </section>

        <!-- VISTA 2: INVESTIGACIÓN CON FUENTES REALES + EXPORTADOR PDF -->
        <section id="sview12-fuentes" class="hidden space-y-6">
            <div class="tectonic-box p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-limestone/15 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-magma font-bold">ENTREGABLE 01 // DOCUMENTO .PDF CON FUENTES</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Investigación y Exportación a PDF</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="runSeismoResearch()" id="btn-seismo-research" class="tectonic-btn px-4 py-2.5 rounded-lg bg-mineralTeal text-basalt font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="search" class="w-4 h-4"></i>
                            <span>Investigar con IA</span>
                        </button>
                        <button onclick="exportSeismoPDF()" class="tectonic-btn px-4 py-2.5 rounded-lg bg-magma text-basalt font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="download" class="w-4 h-4"></i>
                            <span>Descargar .PDF</span>
                        </button>
                    </div>
                </div>

                <!-- Controles de Consulta y Datos del Estudiante -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
                    <div class="md:col-span-6">
                        <label class="font-mono text-xs text-limestone/80 font-bold block mb-1">Tema a investigar:</label>
                        <input type="text" id="seismo-query-input" value="La Singularidad Tecnológica, automejora recursiva de la IA y las declaraciones de Elon Musk sobre la llegada de la Superinteligencia" class="w-full bg-basalt border border-limestone/25 rounded-lg px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-magma">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-limestone/80 font-bold block mb-1">Nombre del Estudiante:</label>
                        <input type="text" id="seismo-student-input" value="Estudiante Investigador" oninput="syncSeismoPDFHeader()" class="w-full bg-basalt border border-limestone/25 rounded-lg px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-magma">
                    </div>
                    <div class="md:col-span-3">
                        <label class="font-mono text-xs text-limestone/80 font-bold block mb-1">Asignatura:</label>
                        <input type="text" id="seismo-course-input" value="Inteligencia Artificial" oninput="syncSeismoPDFHeader()" class="w-full bg-basalt border border-limestone/25 rounded-lg px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-magma">
                    </div>
                </div>

                <!-- Hoja Blanca Formateada para Exportar a PDF -->
                <div class="bg-basalt/90 p-4 sm:p-7 rounded-xl border border-limestone/15">
                    <div id="seismo-pdf-sheet" class="bg-white text-slate-900 max-w-4xl mx-auto p-6 sm:p-10 rounded-lg shadow-2xl space-y-5">
                        <div class="border-b-2 border-slate-900 pb-4 flex flex-col sm:flex-row sm:items-end justify-between gap-3">
                            <div>
                                <span class="font-mono text-xs font-bold uppercase text-orange-600">Informe de Investigación Académica</span>
                                <h3 class="font-display text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">La Superinteligencia en la Era de la Singularidad</h3>
                            </div>
                            <div class="font-mono text-xs text-slate-600 sm:text-right">
                                <div><strong>Estudiante:</strong> <span id="seismo-pdf-author">Estudiante Investigador</span></div>
                                <div><strong>Curso:</strong> <span id="seismo-pdf-course">Inteligencia Artificial</span></div>
                            </div>
                        </div>

                        <div id="seismo-pdf-body" class="space-y-3.5 text-sm text-slate-800 leading-relaxed">
                            <p><strong>1. ¿Qué es la Singularidad Tecnológica?:</strong> Es el instante en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Planteado por pensadores como I. J. Good (1965), Vernor Vinge (1993) y Ray Kurzweil, representa un cambio radical en la historia tecnológica.</p>
                            <p><strong>2. Automejora Recursiva y Superinteligencia:</strong> Cuando una IA logra analizar y reescribir su propio código fuente, cada nueva versión diseña otra más avanzada en ciclos cada vez más rápidos. Así surge una <em>Superinteligencia</em> millones de veces más lista que todas las mentes de la Tierra juntas.</p>
                            <p><strong>3. Postura de Empresarios Tecnológicos (Elon Musk):</strong> Líderes como Elon Musk (fundador de xAI) sostienen que este avance ya ha llegado. El crecimiento acelerado del poder de cómputo y el razonamiento autónomo indican que la inteligencia artificial superará pronto la capacidad intelectual colectiva humana.</p>
                            <p><strong>4. Oportunidades y Alineación Ética:</strong> Una Superinteligencia puede impulsar avances decisivos en ciencia, salud y energía, pero exige asegurar su alineación ética para proteger y beneficiar a toda la humanidad.</p>
                        </div>

                        <div class="pt-4 border-t border-slate-300">
                            <h4 class="font-mono text-xs font-bold uppercase text-slate-900 mb-2">Fuentes de Información Consultadas</h4>
                            <ul id="seismo-pdf-sources" class="space-y-1.5 text-xs text-slate-700 list-disc pl-5">
                                <li><strong>Good, I. J. (1965).</strong> <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers, Vol. 6.</li>
                                <li><strong>Vinge, V. (1993).</strong> <em>The Coming Technological Singularity</em>. NASA Vision-21 Symposium.</li>
                                <li><strong>Kurzweil, R. (2024).</strong> <em>The Singularity Is Nearer: When We Merge with AI</em>. Viking Press.</li>
                                <li><strong>Bostrom, N. (2014).</strong> <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.</li>
                                <li><strong>Musk, E. (2024–2026).</strong> Conferencias sobre xAI, supercomputación y la llegada de la Superinteligencia Artificial.</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VISTA 3: GUION PARA AVATAR Y VOZ CLONADA (MÁX. 2 MIN) -->
        <section id="sview12-guion" class="hidden space-y-6">
            <div class="tectonic-box p-6 sm:p-8 space-y-6">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 border-b border-limestone/15 pb-5">
                    <div>
                        <span class="font-mono text-xs uppercase text-magma font-bold">ENTREGABLE 02 // VIDEO CON AVATAR + VOZ CLONADA (MÁX. 2 MIN)</span>
                        <h2 class="font-display text-2xl sm:text-3xl font-bold text-white mt-1">Guion Cronometrado y Apoyo Multimedia</h2>
                    </div>
                    <div class="flex flex-wrap gap-2.5">
                        <button onclick="generateSeismoScript()" id="btn-seismo-script" class="tectonic-btn px-4 py-2.5 rounded-lg bg-magma text-basalt font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="sparkles" class="w-4 h-4"></i>
                            <span>Nuevo Guion con IA</span>
                        </button>
                        <button onclick="copySeismoScript()" class="tectonic-btn px-4 py-2.5 rounded-lg bg-mineralTeal text-basalt font-mono text-xs font-bold uppercase flex items-center gap-2">
                            <i data-lucide="copy" class="w-4 h-4"></i>
                            <span>Copiar Guion</span>
                        </button>
                    </div>
                </div>

                <!-- Contadores de Tiempo y Voz -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 font-mono text-xs">
                    <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15 flex items-center justify-between">
                        <span class="text-limestone/70">DURACIÓN ESTIMADA:</span>
                        <span id="seismo-time-badge" class="text-magma font-bold text-sm">01:39 / 02:00 MAX</span>
                    </div>
                    <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15 flex items-center justify-between">
                        <span class="text-limestone/70">PALABRAS:</span>
                        <span id="seismo-words-badge" class="text-white font-bold text-sm">223 palabras</span>
                    </div>
                    <button onclick="toggleSeismoVoice()" id="btn-seismo-voice" class="tectonic-btn p-3.5 rounded-xl bg-mineralTeal/15 hover:bg-mineralTeal/25 border border-mineralTeal/40 text-mineralTeal font-bold uppercase flex items-center justify-center gap-2">
                        <i data-lucide="volume-2" class="w-4 h-4"></i>
                        <span>Escuchar Lectura Demo</span>
                    </button>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <div class="lg:col-span-7">
                        <textarea id="seismo-script-area" rows="10" oninput="recalcSeismoScript()" class="w-full bg-basalt border border-limestone/25 rounded-xl p-5 text-sm text-limestone leading-relaxed focus:outline-none focus:border-magma">Hola. Hoy quiero compartir contigo mi investigación sobre la Superinteligencia en la era de la Singularidad.

Imagina el momento exacto en el futuro cercano en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que puede mejorarse a sí misma sin ayuda humana. Al reescribir su propio código, cada nueva versión crea otra más inteligente en cuestión de minutos.

De este proceso nace una Superinteligencia: una mente millones de veces más lista que todas las mentes de la Tierra juntas. Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado y lo estamos viendo con el crecimiento acelerado de la inteligencia artificial.

Para nosotros, la Singularidad puede traer grandes avances científicos y médicos, siempre que sepamos guiar su desarrollo con responsabilidad y ética.

Muchas gracias por ver este video.</textarea>
                    </div>

                    <div class="lg:col-span-5 space-y-3 font-mono text-xs">
                        <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15">
                            <span class="text-magma font-bold">00:00 - 00:22 // ESCENA 1</span>
                            <p class="font-sans text-limestone/80 mt-1">Tu avatar con voz clonada presenta el concepto de Singularidad.</p>
                        </div>
                        <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15">
                            <span class="text-mineralTeal font-bold">00:22 - 00:55 // ESCENA 2</span>
                            <p class="font-sans text-limestone/80 mt-1">Gráfico de automejora recursiva y el sismógrafo de esta estación.</p>
                        </div>
                        <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15">
                            <span class="text-magma font-bold">00:55 - 01:22 // ESCENA 3</span>
                            <p class="font-sans text-limestone/80 mt-1">Imágenes de supercomputación y referencia a Elon Musk y la Superinteligencia.</p>
                        </div>
                        <div class="p-3.5 rounded-xl bg-basalt border border-limestone/15">
                            <span class="text-mineralTeal font-bold">01:22 - 01:39 // ESCENA 4</span>
                            <p class="font-sans text-limestone/80 mt-1">Cierre con tu avatar destacando la ética y el impacto en la humanidad.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <script>
        lucide.createIcons();
        const apiKey = "";

        // Notificación tipo toast (sin alert())
        function seismoNotify(msg) {
            const box = document.getElementById('seismo-toast-container');
            const el = document.createElement('div');
            el.className = 'pointer-events-auto bg-basaltPanel border border-magma text-white px-4 py-2.5 rounded-lg font-mono text-xs font-semibold shadow-xl transition-all duration-300 opacity-0 translate-y-2';
            el.textContent = msg;
            box.appendChild(el);
            requestAnimationFrame(() => el.classList.remove('opacity-0', 'translate-y-2'));
            setTimeout(() => {
                el.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => el.remove(), 300);
            }, 3200);
        }

        // Navegación entre pestañas
        function switchSeismoTab(tabName) {
            ['sismografo', 'fuentes', 'guion'].forEach(t => {
                document.getElementById(`sview12-${t}`).classList.add('hidden');
                const dBtn = document.getElementById(`stab12-${t}`);
                const mBtn = document.getElementById(`smtab12-${t}`);
                if (dBtn) {
                    dBtn.classList.remove('bg-magma', 'text-basalt', 'font-bold');
                    dBtn.classList.add('text-limestone/75');
                }
                if (mBtn) {
                    mBtn.classList.remove('bg-magma', 'text-basalt');
                    mBtn.classList.add('text-limestone/75');
                }
            });

            document.getElementById(`sview12-${tabName}`).classList.remove('hidden');
            const activeD = document.getElementById(`stab12-${tabName}`);
            const activeM = document.getElementById(`smtab12-${tabName}`);
            if (activeD) {
                activeD.classList.remove('text-limestone/75');
                activeD.classList.add('bg-magma', 'text-basalt', 'font-bold');
            }
            if (activeM) {
                activeM.classList.remove('text-limestone/75');
                activeM.classList.add('bg-magma', 'text-basalt');
            }
        }

        // ==========================================
        // SISMÓGRAFO DE RUPTURA COGNITIVA EN CANVAS 2D
        // ==========================================
        const seismoCanvas = document.getElementById('seismo-canvas');
        const seismoCtx = seismoCanvas.getContext('2d');
        let seismoTension = 74;
        let traceHistory = [];

        function resizeSeismoCanvas() {
            if (!seismoCanvas.parentElement) return;
            seismoCanvas.width = seismoCanvas.parentElement.clientWidth;
            seismoCanvas.height = seismoCanvas.parentElement.clientHeight;
            traceHistory = new Array(Math.max(40, Math.floor(seismoCanvas.width / 3))).fill(0);
        }

        function drawSeismograph() {
            if (!seismoCtx) return;
            const w = seismoCanvas.width;
            const h = seismoCanvas.height;
            const midY = h / 2;

            seismoCtx.fillStyle = '#111312';
            seismoCtx.fillRect(0, 0, w, h);

            // Línea base de referencia
            seismoCtx.strokeStyle = 'rgba(231, 229, 224, 0.12)';
            seismoCtx.lineWidth = 1;
            seismoCtx.beginPath();
            seismoCtx.moveTo(0, midY);
            seismoCtx.lineTo(w, midY);
            seismoCtx.stroke();

            // Generar nuevo pulso sísmico según tensión de automejora
            const maxAmp = (h * 0.42) * (seismoTension / 100);
            const spike = (Math.random() - 0.5) * 2 * maxAmp * (Math.random() > 0.72 ? 1.35 : 0.45);
            traceHistory.push(spike);
            if (traceHistory.length > Math.floor(w / 3)) {
                traceHistory.shift();
            }

            // Dibujar traza del sismógrafo
            seismoCtx.beginPath();
            seismoCtx.lineWidth = 2.2;
            seismoCtx.strokeStyle = seismoTension > 75 ? '#F97316' : '#14B8A6';
            for (let i = 0; i < traceHistory.length; i++) {
                const x = i * 3;
                const y = midY + traceHistory[i];
                if (i === 0) seismoCtx.moveTo(x, y);
                else seismoCtx.lineTo(x, y);
            }
            seismoCtx.stroke();

            // Aguja registradora al final de la traza
            const lastX = (traceHistory.length - 1) * 3;
            const lastY = midY + traceHistory[traceHistory.length - 1];
            seismoCtx.beginPath();
            seismoCtx.arc(lastX, lastY, 4, 0, Math.PI * 2);
            seismoCtx.fillStyle = '#FFFFFF';
            seismoCtx.fill();

            requestAnimationFrame(drawSeismograph);
        }

        document.getElementById('seismo-slider').addEventListener('input', (e) => {
            seismoTension = parseInt(e.target.value);
            const label = document.getElementById('seismo-rate-label');
            const badge = document.getElementById('seismo-mag-badge');
            const cap = document.getElementById('seismo-caption');

            const mag = (3.5 + (seismoTension / 100) * 6.5).toFixed(1);
            label.textContent = `${seismoTension}% // ${seismoTension > 75 ? 'Singularidad' : seismoTension > 35 ? 'Recursiva' : 'Herramienta'}`;
            if (seismoTension < 35) {
                badge.textContent = `MAGNITUD ${mag} // HERRAMIENTA`;
                cap.textContent = 'Fase inicial: la IA opera bajo programación humana directa sin modificar su propia arquitectura.';
            } else if (seismoTension < 75) {
                badge.textContent = `MAGNITUD ${mag} // RECURSIÓN`;
                cap.textContent = 'Cada ciclo de automejora sin ayuda humana libera un salto exponencial de inteligencia, acercándonos a millones de veces la mente humana combinada.';
            } else {
                badge.textContent = `MAGNITUD ${mag} // SINGULARIDAD`;
                cap.textContent = 'Ruptura total: Superinteligencia millones de veces más lista que todas las mentes de la Tierra juntas (advertencia de Elon Musk).';
            }
        });

        // ==========================================
        // GEMINI API CON REINTENTOS (BACKOFF)
        // ==========================================
        async function callSeismoGemini(payload, retries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            let delay = 1000;
            for (let i = 0; i < retries; i++) {
                try {
                    const res = await fetch(url, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (res.ok) return await res.json();
                } catch (err) {
                    if (i === retries - 1) throw err;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
        }

        async function runSeismoResearch() {
            const q = document.getElementById('seismo-query-input').value.trim();
            if (!q) return seismoNotify('Escribe un tema primero.');

            const btn = document.getElementById('btn-seismo-research');
            btn.disabled = true;
            btn.innerHTML = `<span>Buscando...</span>`;

            try {
                const payload = {
                    contents: [{ parts: [{ text: `Investiga y redacta 4 párrafos académicos claros en español sobre: ${q}. Usa etiquetas <p> y <strong>.` }] }],
                    tools: [{ "google_search": {} }]
                };
                const data = await callSeismoGemini(payload);
                const cand = data?.candidates?.[0];
                const txt = cand?.content?.parts?.[0]?.text;

                if (txt) {
                    const html = txt.includes('<p>') ? txt : txt.split('\n\n').map(p => `<p>${p.replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>')}</p>`).join('');
                    document.getElementById('seismo-pdf-body').innerHTML = html;

                    const attrs = cand.groundingMetadata?.groundingAttributions || [];
                    const links = attrs.map(a => a.web).filter(w => w?.uri && w?.title);
                    if (links.length > 0) {
                        document.getElementById('seismo-pdf-sources').innerHTML = links.map(l => `
                            <li><strong>${l.title}</strong> — <a href="${l.uri}" target="_blank" class="underline text-orange-600">${l.uri}</a></li>
                        `).join('');
                    }
                    seismoNotify('Investigación actualizada con fuentes.');
                }
            } catch (e) {
                seismoNotify('Contenido base listo para exportar a PDF.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="search" class="w-4 h-4"></i><span>Investigar con IA</span>`;
                lucide.createIcons();
            }
        }

        function recalcSeismoScript() {
            const txt = document.getElementById('seismo-script-area').value.trim();
            const words = txt ? txt.split(/\s+/).length : 0;
            const secs = Math.round((words / 135) * 60);
            const m = Math.floor(secs / 60);
            const s = secs % 60;
            document.getElementById('seismo-words-badge').textContent = `${words} palabras`;
            document.getElementById('seismo-time-badge').textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')} / 02:00 MAX`;
        }

        async function generateSeismoScript() {
            const btn = document.getElementById('btn-seismo-script');
            btn.disabled = true;
            btn.innerHTML = `<span>Generando...</span>`;

            try {
                const payload = {
                    contents: [{
                        parts: [{
                            text: "Escribe un guion claro en primera persona de 215 palabras (menos de 2 minutos) para un video con avatar y voz clonada sobre la Superinteligencia en la era de la Singularidad, explicando cómo la IA deja de ser herramienta para mejorarse a sí misma sin ayuda humana y mencionando a Elon Musk. Solo texto hablado."
                        }]
                    }]
                };
                const data = await callSeismoGemini(payload);
                const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                if (text) {
                    document.getElementById('seismo-script-area').value = text.trim();
                    recalcSeismoScript();
                    seismoNotify('Nuevo guion generado.');
                }
            } catch (e) {
                seismoNotify('Puedes editar el guion directamente.');
            } finally {
                btn.disabled = false;
                btn.innerHTML = `<i data-lucide="sparkles" class="w-4 h-4"></i><span>Nuevo Guion con IA</span>`;
                lucide.createIcons();
            }
        }

        function copySeismoScript() {
            const area = document.getElementById('seismo-script-area');
            area.select();
            document.execCommand('copy');
            seismoNotify('Guion copiado al portapapeles.');
        }

        let seismoSpeaking = false;
        function toggleSeismoVoice() {
            if (!('speechSynthesis' in window)) return seismoNotify('Voz no disponible en este navegador.');
            const btn = document.getElementById('btn-seismo-voice');
            if (seismoSpeaking) {
                window.speechSynthesis.cancel();
                seismoSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
                return;
            }
            const u = new SpeechSynthesisUtterance(document.getElementById('seismo-script-area').value);
            u.lang = 'es-ES';
            u.onend = () => {
                seismoSpeaking = false;
                btn.innerHTML = `<i data-lucide="volume-2" class="w-4 h-4"></i><span>Escuchar Lectura Demo</span>`;
                lucide.createIcons();
            };
            seismoSpeaking = true;
            btn.innerHTML = `<i data-lucide="square" class="w-4 h-4"></i><span>Detener Voz</span>`;
            lucide.createIcons();
            window.speechSynthesis.speak(u);
        }

        function syncSeismoPDFHeader() {
            document.getElementById('seismo-pdf-author').textContent = document.getElementById('seismo-student-input').value || 'Estudiante';
            document.getElementById('seismo-pdf-course').textContent = document.getElementById('seismo-course-input').value || 'Inteligencia Artificial';
        }

        function exportSeismoPDF() {
            const sheet = document.getElementById('seismo-pdf-sheet');
            seismoNotify('Generando informe .PDF...');
            const opt = {
                margin: 0.45,
                filename: 'Sismografo12_Singularidad_Superinteligencia.pdf',
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2 },
                jsPDF: { unit: 'in', format: 'letter', orientation: 'portrait' }
            };
            html2pdf().set(opt).from(sheet).save().then(() => {
                seismoNotify('¡PDF descargado correctamente!');
            }).catch(() => window.print());
        }

        window.addEventListener('resize', resizeSeismoCanvas);
        window.onload = function() {
            resizeSeismoCanvas();
            drawSeismograph();
            recalcSeismoScript();
        };
    </script>
</body>
</html>