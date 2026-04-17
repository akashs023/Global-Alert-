<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NEXUS | Global Intelligence Hub</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for Analytics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Plotly.js for 3D Globe -->
    <script src="https://cdn.plot.ly/plotly-2.27.0.min.js"></script>
    
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;700;900&family=Space+Mono:wght@400;700&display=swap');

        :root {
            --bg-base: #050505;
            --panel-bg: rgba(15, 23, 42, 0.6);
            --panel-border: rgba(51, 65, 85, 0.5);
            --accent-cyan: #06b6d4;
            --accent-rose: #f43f5e;
            --accent-emerald: #10b981;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background-color: var(--bg-base);
            background-image: 
                radial-gradient(at 0% 0%, rgba(6, 182, 212, 0.15) 0px, transparent 50%),
                radial-gradient(at 100% 0%, rgba(244, 63, 94, 0.15) 0px, transparent 50%);
            background-attachment: fixed;
            color: #f8fafc;
            overflow-x: hidden;
        }

        .font-mono { font-family: 'Space Mono', monospace; }

        /* Bento Box Glass Panels */
        .bento-panel {
            background: var(--panel-bg);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid var(--panel-border);
            border-radius: 1.5rem;
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s ease, border-color 0.3s ease;
        }
        .bento-panel:hover {
            border-color: rgba(255, 255, 255, 0.2);
        }

        /* Chart & Globe Container strict sizing */
        .chart-container {
            position: relative;
            width: 100%;
            height: 250px;
        }
        .globe-container {
            position: relative;
            width: 100%;
            height: 400px;
        }
        @media (max-width: 768px) {
            .globe-container { height: 300px; }
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(255, 255, 255, 0.2); border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(255, 255, 255, 0.4); }

        /* Animations */
        @keyframes slideIn { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
        @keyframes fadeOut { from { opacity: 1; transform: translateX(0); } to { opacity: 0; transform: translateX(20px); } }
        .toast-enter { animation: slideIn 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        .toast-exit { animation: fadeOut 0.4s ease-out forwards; }
        
        .live-ping {
            position: relative;
            display: inline-block;
            width: 8px; height: 8px;
            background-color: var(--accent-emerald);
            border-radius: 50%;
        }
        .live-ping::after {
            content: '';
            position: absolute; top: 0; left: 0; right: 0; bottom: 0;
            border-radius: 50%; border: 2px solid var(--accent-emerald);
            animation: ping 1.5s cubic-bezier(0, 0, 0.2, 1) infinite;
        }
        @keyframes ping { 75%, 100% { transform: scale(2.5); opacity: 0; } }
    </style>
</head>
<body class="antialiased selection:bg-cyan-500 selection:text-white">

    <!-- Chosen Palette: Deep Space Bioluminescence. Background: Slate-950/Black. Accents: Cyan-500 (Tech/Info), Rose-500 (Critical/Seismic), Emerald-500 (Positive/Live status). -->
    <!-- Application Structure Plan: A highly engaging "Bento Box" dashboard architecture. Designed to look like a futuristic command center. 
         1. Header: Branding and real-time status.
         2. Hero (Top Full): A 3D interactive WebGL globe plotting real-world data to create immediate "wow" factor and spatial context.
         3. Grid System: Divides data into digestible chunks—Executive Briefing (Text), Analytics (Chart.js), Live Events (Scrollable List), and News Wire (Grid). This structure prioritizes scanning and discovering relationships between different global data points. -->
    <!-- Visualization & Content Choices: 
         1. Spatial Context -> 3D Interactive Globe (Plotly.js) -> Instead of a list, plotting coordinates on an orthographic projection allows users to visualize global hotspots intuitively.
         2. Anomaly Distribution -> Doughnut Chart (Chart.js) -> Provides a quick breakdown of alert severities.
         3. Notifications -> Animated Toasts -> Simulates a live data feed terminal.
         4. NO SVG/Mermaid used. Unicode used for iconography. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <!-- Live Alerts Container -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-4 w-full max-w-sm px-4 md:px-0"></div>

    <!-- Navigation Bar -->
    <nav class="fixed top-0 w-full z-40 bg-black/50 backdrop-blur-lg border-b border-white/10">
        <div class="max-w-[90rem] mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex items-center gap-3">
                    <span class="text-3xl drop-shadow-[0_0_10px_rgba(6,182,212,0.8)]">🌐</span>
                    <div class="flex flex-col">
                        <span class="font-black text-2xl tracking-widest text-white leading-none">NEXUS</span>
                        <span class="text-[10px] text-cyan-400 font-mono tracking-[0.3em] uppercase mt-1">Global Command</span>
                    </div>
                </div>
                <div class="flex items-center gap-6">
                    <div class="hidden md:flex flex-col text-right">
                        <span id="live-clock" class="text-lg font-mono text-white font-bold tracking-wider">--:--:--</span>
                        <span id="live-date" class="text-xs text-slate-400 font-medium">---</span>
                    </div>
                    <div class="bg-emerald-500/10 border border-emerald-500/30 px-3 py-1.5 rounded-full flex items-center gap-2">
                        <span class="live-ping"></span>
                        <span class="text-xs font-bold text-emerald-400 tracking-wider uppercase">System Live</span>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content Grid -->
    <main class="max-w-[90rem] mx-auto px-4 sm:px-6 lg:px-8 pt-28 pb-12">
        
        <!-- Context Intro -->
        <div class="mb-8 pl-2">
            <h1 class="text-3xl md:text-4xl font-bold text-white mb-2">Planetary Overview</h1>
            <p class="text-slate-400 max-w-3xl text-sm md:text-base leading-relaxed">
                Welcome to NEXUS. This dashboard provides a synthesized, real-time view of critical global events. Interact with the 3D telemetry globe to locate seismic anomalies, review the daily executive briefing for macroeconomic context, and monitor the live news wire for geopolitical shifts.
            </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

            <!-- BENTO ROW 1: Globe & Briefing -->
            
            <!-- 3D Globe Section -->
            <section class="lg:col-span-8 bento-panel p-6 flex flex-col relative overflow-hidden group">
                <div class="absolute top-0 right-0 w-64 h-64 bg-cyan-500/10 rounded-full blur-[80px] -z-10 group-hover:bg-cyan-500/20 transition-colors"></div>
                <div class="flex justify-between items-center mb-2 z-10">
                    <div class="flex items-center gap-2">
                        <span class="text-xl">🛰️</span>
                        <h2 class="text-lg font-bold text-white uppercase tracking-wider">Telemetry & Geophysics</h2>
                    </div>
                    <span class="text-xs font-mono text-cyan-400 bg-cyan-400/10 px-2 py-1 rounded">Interactive WebGL</span>
                </div>
                <p class="text-xs text-slate-400 mb-4 z-10">Drag to rotate the globe. Hover over data points to view specific seismic magnitude details and coordinates.</p>
                <div id="globe-plot" class="globe-container z-10"></div>
            </section>

            <!-- Daily Briefing Section -->
            <section class="lg:col-span-4 bento-panel p-6 flex flex-col relative">
                <div class="flex items-center gap-2 mb-4">
                    <span class="text-xl">📋</span>
                    <h2 class="text-lg font-bold text-white uppercase tracking-wider">Executive Briefing</h2>
                </div>
                <p class="text-xs text-slate-400 mb-6 border-b border-slate-700 pb-4">A curated daily summary of macro-trends, financial shifts, and global advisories intended for strategic planning.</p>
                
                <div class="flex-grow flex flex-col justify-center">
                    <div class="relative">
                        <span class="absolute -top-4 -left-2 text-4xl text-slate-700 font-serif">"</span>
                        <p class="text-lg md:text-xl font-light text-slate-200 leading-relaxed italic relative z-10 pl-4" id="daily-message">
                            Global tech indices show marked resilience following new AI regulatory frameworks in Europe. Meanwhile, logistical networks in the Pacific remain on high alert due to elevated seismic activities. Maintain localized operational redundancies.
                        </p>
                    </div>
                    <div class="mt-8 flex items-center gap-3 pl-4">
                        <div class="w-10 h-10 rounded-full bg-gradient-to-br from-cyan-400 to-blue-600 flex items-center justify-center font-bold text-white">AI</div>
                        <div>
                            <p class="text-sm font-bold text-white">NEXUS Insight Engine</p>
                            <p class="text-xs font-mono text-cyan-400">Automated Synthesis</p>
                        </div>
                    </div>
                </div>
            </section>

            <!-- BENTO ROW 2: Analytics, Feed, News -->

            <!-- Analytics Chart Section -->
            <section class="lg:col-span-3 bento-panel p-6 flex flex-col">
                <div class="flex items-center gap-2 mb-2">
                    <span class="text-xl">📊</span>
                    <h2 class="text-lg font-bold text-white uppercase tracking-wider">Threat Matrix</h2>
                </div>
                <p class="text-xs text-slate-400 mb-6">Proportional breakdown of active global alerts categorized by severity level over the past 24 hours.</p>
                <div class="chart-container flex-grow flex items-center justify-center">
                    <canvas id="analyticsChart"></canvas>
                </div>
            </section>

            <!-- Live Event Feed Section -->
            <section class="lg:col-span-4 bento-panel p-6 flex flex-col">
                <div class="flex justify-between items-center mb-2">
                    <div class="flex items-center gap-2">
                        <span class="text-xl">⚡</span>
                        <h2 class="text-lg font-bold text-white uppercase tracking-wider">Live Event Stream</h2>
                    </div>
                </div>
                <p class="text-xs text-slate-400 mb-4">Chronological feed of significant geophysical and geopolitical anomalies.</p>
                
                <div class="flex-grow overflow-y-auto pr-2 space-y-3" id="event-feed">
                    <!-- JS Populated -->
                </div>
            </section>

            <!-- Global News Section -->
            <section class="lg:col-span-5 bento-panel p-6 flex flex-col">
                <div class="flex justify-between items-center mb-2">
                    <div class="flex items-center gap-2">
                        <span class="text-xl">📰</span>
                        <h2 class="text-lg font-bold text-white uppercase tracking-wider">Global Wire</h2>
                    </div>
                    <select id="news-filter" class="bg-black/50 border border-slate-700 text-slate-300 text-xs font-mono rounded-lg outline-none focus:border-cyan-500 px-3 py-1.5 transition-colors cursor-pointer">
                        <option value="all">ALL SECTORS</option>
                        <option value="tech">TECHNOLOGY</option>
                        <option value="econ">ECONOMICS</option>
                        <option value="geo">GEOPOLITICS</option>
                    </select>
                </div>
                <p class="text-xs text-slate-400 mb-4">Real-time headlines aggregated from verified international news syndicates. Filter by sector.</p>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 overflow-y-auto" id="news-grid">
                    <!-- JS Populated -->
                </div>
            </section>

        </div>
    </main>

    <script>
        // --- 1. DATA STATE ---
        const mapData = [
            { lat: 35.6895, lon: 139.6917, mag: 5.2, loc: "Tokyo, Japan", type: "seismic" },
            { lat: 37.7749, lon: -122.4194, mag: 3.8, loc: "San Francisco, USA", type: "seismic" },
            { lat: -8.4095, lon: 115.1889, mag: 6.1, loc: "Bali, Indonesia", type: "seismic" },
            { lat: 39.0742, lon: 21.8243, mag: 4.2, loc: "Central Greece", type: "seismic" },
            { lat: -33.4489, lon: -70.6693, mag: 5.5, loc: "Santiago, Chile", type: "seismic" },
            { lat: 61.2181, lon: -149.9003, mag: 4.8, loc: "Anchorage, USA", type: "seismic" },
            { lat: 41.9028, lon: 12.4964, mag: 2.1, loc: "Rome, Italy", type: "seismic" }
        ];

        const newsWire = [
            { id: 1, category: "tech", title: "Quantum Supremacy Achieved in New 1000-Qubit Architecture", source: "Tech Global", time: "10m" },
            { id: 2, category: "econ", title: "Emerging Markets Rally as Central Banks Signal Rate Cuts", source: "Financial Times", time: "45m" },
            { id: 3, category: "geo", title: "Historic Climate Accord Signed in Geneva Regulating Ocean Mining", source: "Reuters", time: "1h" },
            { id: 4, category: "tech", title: "Autonomous Logistics Network Deployed Across European Rail", source: "Wired", time: "2h" },
            { id: 5, category: "econ", title: "Silicon Valley Giants Report Record Quarterly Earnings", source: "Bloomberg", time: "3h" },
            { id: 6, category: "geo", title: "Diplomatic Talks Resume in Pacific Rim Following Trade Disputes", source: "BBC Global", time: "4h" }
        ];

        const alertQueue = [
            { type: 'seismic', title: "SEISMIC ANOMALY", desc: "Magnitude 5.8 detected offshore near Wellington, NZ.", color: "rose" },
            { type: 'info', title: "MARKET UPDATE", desc: "Asian markets open with high volatility. Trading curbs active.", color: "cyan" },
            { type: 'weather', title: "ATMOSPHERIC ALERT", desc: "Category 4 Cyclone forming in the Bay of Bengal.", color: "rose" },
            { type: 'system', title: "SYSTEM OPTIMIZATION", desc: "NEXUS routing algorithms updated successfully.", color: "emerald" }
        ];

        // --- 2. INITIALIZATION FUNCTIONS ---
        function initTime() {
            const clockEl = document.getElementById('live-clock');
            const dateEl = document.getElementById('live-date');
            
            setInterval(() => {
                const now = new Date();
                clockEl.textContent = now.toLocaleTimeString('en-US', { hour12: false, hour: '2-digit', minute:'2-digit', second:'2-digit' }) + ' UTC';
            }, 1000);

            const options = { weekday: 'short', year: 'numeric', month: 'short', day: 'numeric' };
            dateEl.textContent = new Date().toLocaleDateString('en-US', options).toUpperCase();
        }

        function renderGlobe() {
            // Plotly Configuration for 3D Globe
            const unpack = (rows, key) => rows.map(row => row[key]);
            
            const lats = unpack(mapData, 'lat');
            const lons = unpack(mapData, 'lon');
            const mags = unpack(mapData, 'mag');
            const texts = mapData.map(d => `${d.loc}<br>Magnitude: ${d.mag}`);
            
            // Scale marker size
            const markerSizes = mags.map(m => m * 4);
            const markerColors = mags.map(m => m > 5.5 ? '#f43f5e' : (m > 4.0 ? '#fbbf24' : '#06b6d4'));

            const data = [{
                type: 'scattergeo',
                mode: 'markers+text',
                lat: lats,
                lon: lons,
                text: texts,
                hoverinfo: 'text',
                marker: {
                    size: markerSizes,
                    color: markerColors,
                    line: { width: 1, color: '#ffffff' },
                    opacity: 0.8
                }
            }];

            const layout = {
                geo: {
                    projection: { type: 'orthographic' }, // This makes it a 3D globe!
                    showcoastlines: true,
                    coastlinecolor: 'rgba(255, 255, 255, 0.2)',
                    showland: true,
                    landcolor: 'rgba(15, 23, 42, 0.8)',
                    showocean: true,
                    oceancolor: 'rgba(0, 0, 0, 0)',
                    showlakes: true,
                    lakecolor: 'rgba(0, 0, 0, 0)',
                    showcountries: true,
                    countrycolor: 'rgba(255, 255, 255, 0.1)',
                    bgcolor: 'rgba(0,0,0,0)', // Transparent background
                },
                paper_bgcolor: 'rgba(0,0,0,0)',
                plot_bgcolor: 'rgba(0,0,0,0)',
                margin: { t: 0, b: 0, l: 0, r: 0 },
                dragmode: 'pan' // Allows rotation
            };

            const config = { responsive: true, displayModeBar: false };
            Plotly.newPlot('globe-plot', data, layout, config);

            // Optional: Auto-rotate the globe slowly
            let lon = 0;
            setInterval(() => {
                lon = (lon + 0.5) % 360;
                Plotly.relayout('globe-plot', { 'geo.center.lon': lon });
            }, 50);
        }

        function renderEventFeed() {
            const container = document.getElementById('event-feed');
            // Sort by magnitude for display
            const sortedData = [...mapData].sort((a, b) => b.mag - a.mag);
            
            container.innerHTML = sortedData.map(ev => {
                const isHigh = ev.mag >= 5.0;
                const color = isHigh ? 'rose' : (ev.mag >= 4.0 ? 'amber' : 'cyan');
                return `
                <div class="flex items-center justify-between p-3 bg-black/40 rounded-xl border border-white/5 hover:border-${color}-500/50 transition-colors cursor-default group">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-lg flex items-center justify-center bg-${color}-500/20 text-${color}-400 font-bold font-mono border border-${color}-500/30 group-hover:scale-105 transition-transform">
                            ${ev.mag.toFixed(1)}
                        </div>
                        <div>
                            <p class="text-sm font-bold text-slate-200">${ev.loc}</p>
                            <p class="text-[10px] text-slate-500 font-mono tracking-widest uppercase">Lat: ${ev.lat.toFixed(2)} | Lon: ${ev.lon.toFixed(2)}</p>
                        </div>
                    </div>
                    ${isHigh ? '<span class="text-lg">🌋</span>' : ''}
                </div>
            `}).join('');
        }

        function renderNewsGrid(filter = 'all') {
            const container = document.getElementById('news-grid');
            const filtered = filter === 'all' ? newsWire : newsWire.filter(n => n.category === filter);
            
            container.innerHTML = filtered.map(news => {
                const catColors = {
                    tech: 'text-cyan-400 bg-cyan-400/10 border-cyan-400/30',
                    econ: 'text-emerald-400 bg-emerald-400/10 border-emerald-400/30',
                    geo: 'text-purple-400 bg-purple-400/10 border-purple-400/30'
                };
                const style = catColors[news.category];
                
                return `
                <div class="bg-black/30 p-4 rounded-xl border border-white/5 hover:bg-white/5 transition-colors flex flex-col justify-between group cursor-pointer">
                    <div>
                        <div class="flex justify-between items-start mb-3">
                            <span class="text-[9px] font-bold uppercase tracking-widest px-2 py-0.5 rounded border ${style}">
                                ${news.category}
                            </span>
                            <span class="text-xs text-slate-500 font-mono">${news.time}</span>
                        </div>
                        <h3 class="text-sm font-bold text-slate-200 group-hover:text-white transition-colors leading-snug">${news.title}</h3>
                    </div>
                    <div class="mt-4 flex items-center gap-2 border-t border-white/5 pt-3">
                        <span class="text-xs">📡</span>
                        <span class="text-xs font-semibold text-slate-400 uppercase tracking-wider">${news.source}</span>
                    </div>
                </div>
            `}).join('');
        }

        function initChart() {
            const ctx = document.getElementById('analyticsChart').getContext('2d');
            Chart.defaults.color = '#94a3b8';
            Chart.defaults.font.family = 'Outfit';

            new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: ['Critical (Level 5)', 'Elevated (Level 3-4)', 'Standard (Level 1-2)'],
                    datasets: [{
                        data: [15, 35, 50],
                        backgroundColor: [
                            'rgba(244, 63, 94, 0.8)', // Rose
                            'rgba(245, 158, 11, 0.8)', // Amber
                            'rgba(6, 182, 212, 0.8)'  // Cyan
                        ],
                        borderColor: ['#050505', '#050505', '#050505'],
                        borderWidth: 2,
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '75%',
                    plugins: {
                        legend: { position: 'bottom', labels: { boxWidth: 10, padding: 20, font: { size: 11 } } },
                        tooltip: { backgroundColor: 'rgba(15, 23, 42, 0.9)', titleFont: { family: 'Outfit' }, bodyFont: { family: 'Outfit', weight: 'bold' }, padding: 12 }
                    }
                }
            });
        }

        // --- 3. DYNAMIC INTERACTION ENGINE ---
        function triggerToast(alertObj) {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            const icon = alertObj.type === 'seismic' ? '🚨' : alertObj.type === 'weather' ? '🌪️' : alertObj.type === 'info' ? '📈' : '⚙️';
            
            toast.className = `toast-enter bg-black/80 backdrop-blur-xl border border-${alertObj.color}-500/50 shadow-[0_0_20px_rgba(0,0,0,0.5)] rounded-2xl p-5 flex gap-4 items-start relative overflow-hidden`;
            toast.innerHTML = `
                <div class="absolute top-0 left-0 w-1 h-full bg-${alertObj.color}-500"></div>
                <div class="text-3xl">${icon}</div>
                <div class="flex-grow">
                    <h4 class="text-sm font-bold text-${alertObj.color}-400 uppercase tracking-widest font-mono mb-1">${alertObj.title}</h4>
                    <p class="text-slate-200 text-sm leading-relaxed">${alertObj.desc}</p>
                </div>
                <button class="text-slate-500 hover:text-white transition-colors" onclick="this.parentElement.remove()">✕</button>
            `;

            container.appendChild(toast);

            // Auto dismiss
            setTimeout(() => {
                if(toast.parentElement) {
                    toast.classList.remove('toast-enter');
                    toast.classList.add('toast-exit');
                    setTimeout(() => toast.remove(), 400);
                }
            }, 8000);
        }

        // --- 4. BOOTSTRAP ---
        window.onload = () => {
            initTime();
            renderGlobe();
            renderEventFeed();
            renderNewsGrid();
            initChart();

            // Setup filters
            document.getElementById('news-filter').addEventListener('change', (e) => renderNewsGrid(e.target.value));

            // Start alert simulation
            let alertIndex = 0;
            setTimeout(() => { // Initial delay
                setInterval(() => {
                    if (alertIndex < alertQueue.length) {
                        triggerToast(alertQueue[alertIndex]);
                        alertIndex++;
                    } else {
                        alertIndex = 0; // Loop simulation
                    }
                }, 15000); // New alert every 15s
            }, 3000);
        };
    </script>
</body>
</html>
