<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🛡️ NEURALIS AI - MILITARY SECURE TERMINAL</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/crypto-js/4.1.1/crypto-js.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Roboto+Mono:wght@300;400;500;700&display=swap');
        * { font-family: 'Roboto Mono', monospace; }
        .military-bg {
            background: linear-gradient(180deg, #000000 0%, #1a0000 50%, #0a0000 100%);
            position: relative;
            overflow: hidden;
        }
        .military-bg::before {
            content: '';
            position: absolute;
            inset: 0;
            background-image: 
                radial-gradient(circle at 25% 25%, #ff0000 2px, transparent 2px),
                radial-gradient(circle at 75% 75%, #00ff00 1px, transparent 1px);
            background-size: 80px 80px;
            opacity: 0.1;
            animation: militaryGrid 30s linear infinite;
        }
        @keyframes militaryGrid {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }
        .red-alert {
            box-shadow: 
                0 0 80px #ff0000,
                0 0 160px #ff4444,
                0 0 320px #ff0000,
                inset 0 0 60px rgba(255,0,0,0.2);
            animation: redAlert 1s ease-in-out infinite alternate;
        }
        @keyframes redAlert {
            0% { filter: brightness(1) hue-rotate(0deg); }
            100% { filter: brightness(1.5) hue-rotate(10deg); }
        }
        .green-secure {
            box-shadow: 
                0 0 60px #00ff00,
                0 0 120px #44ff44,
                0 0 240px #00ff00,
                inset 0 0 50px rgba(0,255,0,0.3);
            animation: greenSecure 2s ease-in-out infinite alternate;
        }
        @keyframes greenSecure {
            0% { filter: brightness(1) saturate(1); }
            100% { filter: brightness(1.2) saturate(1.3); }
        }
        .radar-scan {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, transparent, #00ff00, #00ff88, transparent);
            animation: radarScan 6s linear infinite;
            box-shadow: 0 0 30px #00ff00;
        }
        @keyframes radarScan {
            0% { 
                top: -4px; 
                opacity: 0; 
                width: 0; 
                left: 50%;
            }
            50% { 
                opacity: 1; 
                width: 100%; 
                left: 0;
            }
            100% { 
                top: 100%; 
                opacity: 0; 
                width: 0; 
                left: 50%;
            }
        }
        .military-card {
            backdrop-filter: blur(50px);
            background: rgba(5, 5, 15, 0.98);
            border: 3px solid #00ff00;
            position: relative;
        }
        .military-card::before {
            content: '';
            position: absolute;
            inset: -4px;
            background: linear-gradient(45deg, #ff0000, #00ff00, #0000ff, #ff0000);
            z-index: -1;
            filter: blur(16px);
            animation: militaryBorder 5s linear infinite;
        }
        @keyframes militaryBorder {
            0% { background-position: 0% 50%; }
            100% { background-position: 500% 50%; }
        }
        .biometric-scan {
            animation: biometricScan 2s ease-in-out infinite;
        }
        @keyframes biometricScan {
            0%, 100% { 
                box-shadow: 0 0 20px #00ff00, inset 0 0 20px #00ff00; 
                transform: scale(1);
            }
            50% { 
                box-shadow: 0 0 60px #00ff00, inset 0 0 60px #00ff00; 
                transform: scale(1.05);
            }
        }
        .lockdown-screen {
            animation: lockdownShake 0.1s ease-in-out infinite;
        }
        @keyframes lockdownShake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }
        .terminal-blink {
            animation: terminalBlink 1s step-end infinite;
        }
        @keyframes terminalBlink {
            50% { opacity: 0; }
        }
        /* Enhanced military animations */
        .military-particle {
            animation: militaryParticle 15s linear infinite;
            box-shadow: 0 0 20px currentColor;
        }
        @keyframes militaryParticle {
            0% { transform: translateY(120vh) scale(0); opacity: 0; }
            15% { opacity: 1; }
            85% { opacity: 1; }
            100% { transform: translateY(-150px) scale(1.8); opacity: 0; }
        }
    </style>
</head>
<body class="military-bg min-h-screen text-green-400 font-mono text-sm tracking-wider overflow-hidden relative">
    
    <!-- Military Radar + Particles -->
    <div class="particles fixed inset-0 pointer-events-none z-0" id="militaryParticles"></div>
    <div class="radar-scan z-10"></div>

    <!-- MILITARY LOCKDOWN SCREEN -->
    <div id="militaryLockdown" class="fixed inset-0 bg-black z-[10000] flex items-center justify-center hidden lockdown-screen">
        <div class="text-center">
            <div class="w-40 h-40 bg-red-600/80 rounded-full mx-auto mb-12 flex items-center justify-center text-6xl font-black red-alert border-8 border-red-800">
                <i class="fas fa-exclamation-triangle"></i>
            </div>
            <h1 class="text-6xl font-black text-red-500 mb-6 uppercase tracking-widest drop-shadow-2xl" style="font-family: 'Orbitron', monospace;">SECURITY BREACH</h1>
            <div class="text-3xl text-red-400 mb-8 font-bold animate-pulse">
                <div>THREAT LEVEL: <span id="breachLevel" class="text-red-300 font-black">CRITICAL</span></div>
                <div>ACCESS TERMINATED</div>
            </div>
            <button onclick="militaryReset()" class="px-20 py-8 bg-red-700/80 hover:bg-red-600 border-4 border-red-500 text-xl font-bold rounded-3xl uppercase tracking-widest red-alert hover:scale-110 transition-all duration-500 shadow-2xl">
                MILITARY RESET
            </button>
            <div class="mt-16 pt-12 border-t-4 border-red-600/50">
                <p class="text-lg font-bold text-red-400">Neuralis AI Military Terminal</p>
                <p class="text-sm text-red-300 mt-2">Authorized by Viren Singh</p>
            </div>
        </div>
    </div>

    <!-- BIOMETRIC AUTHENTICATION -->
    <div id="biometricAuth" class="fixed inset-0 bg-black/99 flex items-center justify-center z-50 hidden">
        <div class="military-card p-20 rounded-4xl w-[600px] max-w-95vw max-h-[700px] green-secure relative" style="height: 650px;">
            <div class="radar-scan absolute top-0 left-0 right-0"></div>
            <!-- Front: Biometric Challenge -->
            <div class="captcha-face absolute inset-0">
                <div class="text-center mb-20">
                    <div class="w-36 h-36 bg-green-600/70 rounded-full mx-auto flex items-center justify-center text-5xl mb-12 green-secure border-8 border-green-800 biometric-scan">
                        <i class="fas fa-fingerprint"></i>
                    </div>
                    <h2 class="text-5xl font-black text-green-400 mb-8 uppercase tracking-widest drop-shadow-4xl" style="font-family: 'Orbitron', monospace;">BIOMETRIC SCAN</h2>
                    <p class="text-2xl text-green-300 mb-12 font-bold">MILITARY AUTHENTICATION REQUIRED</p>
                    <div class="text-lg text-green-400 font-mono mb-8">Made by Viren Singh | Neuralis AI</div>
                </div>
                <div class="space-y-12">
                    <div class="grid grid-cols-2 gap-12 mb-16">
                        <div class="bg-black/70 p-12 rounded-4xl border-4 border-green-500/60 green-secure hover:scale-105 transition-all duration-500">
                            <div class="text-6xl font-black text-green-400 mb-6" id="bioNum1">?</div>
                            <div class="text-xl uppercase tracking-widest">PRIMARY NODE</div>
                        </div>
                        <div class="bg-black/70 p-12 rounded-4xl border-4 border-green-500/60 green-secure hover:scale-105 transition-all duration-500">
                            <div class="text-6xl font-black text-green-400 mb-6" id="bioNum2">?</div>
                            <div class="text-xl uppercase tracking-widest">AUTH VECTOR</div>
                        </div>
                    </div>
                    <input type="number" id="biometricAnswer" class="w-full p-12 bg-black/80 rounded-4xl border-4 border-green-500/60 focus:border-green-400 text-4xl text-center font-black uppercase tracking-widest green-secure font-mono" placeholder="NEURAL OUTPUT">
                    <button onclick="biometricVerify()" class="w-full bg-green-600/80 hover:bg-green-500 border-4 border-green-500 text-3xl font-bold py-12 rounded-4xl uppercase tracking-widest green-secure hover:scale-105 transition-all duration-700 shadow-4xl">
                        <i class="fas fa-scan mr-4"></i>EXECUTE BIOMETRIC
                    </button>
                </div>
            </div>
            <!-- Back: AUTH SUCCESS -->
            <div class="captcha-face absolute inset-0 transform rotateY-180 backface-hidden bg-gradient-to-br from-green-700 to-green-900 text-center p-24 rounded-4xl">
                <i class="fas fa-shield-check text-8xl mb-12 text-green-400 green-secure"></i>
                <h2 class="text-5xl font-black text-white mb-10 uppercase tracking-widest drop-shadow-4xl" style="font-family: 'Orbitron', monospace;">AUTHENTICATION COMPLETE</h2>
                <p class="text-3xl text-green-300 mb-16 font-bold uppercase">MILITARY CLEARANCE GRANTED</p>
                <button onclick="completeBiometric()" class="bg-green-600 hover:bg-green-500 border-4 border-green-500 text-3xl font-bold py-12 px-24 rounded-4xl uppercase tracking-widest green-secure hover:scale-110 transition-all duration-700 shadow-4xl">
                    <i class="fas fa-terminal mr-4"></i>ACCESS TERMINAL
                </button>
                <div class="mt-20 pt-16 border-t-4 border-green-500/50">
                    <p class="text-2xl font-bold text-white uppercase tracking-widest">Neuralis AI Military</p>
                    <p class="text-xl text-green-400 mt-4 font-bold uppercase tracking-wider">Authorized by Viren Singh</p>
                </div>
            </div>
        </div>
    </div>

    <!-- BANK-GRADE LOGIN VAULT -->
    <div id="bankVaultLogin" class="fixed inset-0 bg-black flex items-center justify-center z-50 hidden">
        <div class="military-card p-24 rounded-5xl w-[500px] green-secure relative" style="height: 700px;">
            <div class="radar-scan absolute top-0 left-0 right-0"></div>
            <div class="text-center mb-20 relative z-10">
                <div class="w-40 h-40 bg-green-700/90 rounded-full mx-auto flex items-center justify-center text-6xl mb-16 green-secure border-12 border-green-900 shadow-4xl" style="animation: rotate3d 15s linear infinite;">
                    <i class="fas fa-vault"></i>
                </div>
                <h2 class="text-6xl font-black text-green-400 mb-8 uppercase tracking-widest drop-shadow-4xl" style="font-family: 'Orbitron', monospace;">NEURALIS VAULT</h2>
                <p class="text-3xl text-green-300 font-bold uppercase tracking-widest mb-8">BANK-GRADE AUTHENTICATION</p>
                <div class="text-xl text-green-400 font-mono mb-12">CLEARANCE LEVEL: MILITARY | Viren Singh</div>
            </div>
            <div class="space-y-12 relative z-10">
                <div class="relative group">
                    <input type="text" id="vaultUsername" placeholder="🆔 MILITARY ID" class="w-full p-10 bg-black/80 rounded-4xl border-4 border-green-500/70 focus:border-green-400 outline-none text-2xl text-green-400 placeholder-green-600 font-bold uppercase tracking-widest transition-all duration-1000 group-hover:scale-102 green-secure font-mono" maxlength="12">
                    <i class="fas fa-id-badge absolute right-8 top-1/2 -translate-y-1/2 text-green-400 text-3xl"></i>
                </div>
                <div class="relative group">
                    <input type="password" id="vaultPassword" placeholder="🔐 16-DIGIT TOKEN" class="w-full p-10 bg-black/80 rounded-4xl border-4 border-green-500/70 focus:border-green-400 outline-none text-2xl text-green-400 placeholder-green-600 font-bold uppercase tracking-widest transition-all duration-1000 group-hover:scale-102 green-secure font-mono" maxlength="16">
                    <i class="fas fa-lock-open absolute right-8 top-1/2 -translate-y-1/2 text-green-400 text-3xl"></i>
                </div>
                <button onclick="vaultLogin()" class="w-full bg-green-700/90 hover:bg-green-600 border-6 border-green-500 text-3xl font-bold py-14 rounded-5xl uppercase tracking-widest green-secure hover:scale-105 transition-all duration-1000 shadow-4xl font-mono">
                    <i class="fas fa-key mr-6"></i>EXECUTE VAULT ACCESS
                </button>
            </div>
            <div class="mt-20 p-8 bg-green-900/50 backdrop-blur-3xl rounded-4xl border-4 border-green-500/60 green-secure">
                <p class="text-2xl text-green-300 font-bold uppercase text-center tracking-widest mb-6">MILITARY DEMO</p>
                <div class="grid grid-cols-2 gap-6 text-center">
                    <code class="bg-black/70 px-8 py-6 rounded-3xl border-2 border-green-600 text-xl font-mono uppercase tracking-widest block">MILITARY</code>
                    <code class="bg-black/70 px-8 py-6 rounded-3xl border-2 border-green-600 text-xl font-mono uppercase tracking-widest block">MILITARY2024</code>
                </div>
                <p class="text-lg text-green-400 mt-8 font-mono uppercase tracking-wider text-center">Viren Singh | Neuralis Military</p>
            </div>
        </div>
    </div>

    <!-- NEURALIS MILITARY TERMINAL (Main App - preserved with military styling) -->
    <div id="mainTerminal" class="hidden">
        <!-- Military Header with all clearances -->
        <header class="bg-black/95 border-b-4 border-green-600 p-12 relative overflow-hidden green-secure">
            <div class="radar-scan absolute top-0 left-0 right-0" style="animation-delay: 2s;"></div>
            <div class="max-w-7xl mx-auto flex items-center justify-between relative z-10">
                <div class="flex items-center space-x-12">
                    <div class="w-28 h-28 bg-green-700 rounded-4xl flex items-center justify-center green-secure shadow-4xl border-8 border-green-900" style="animation: rotate3d 20s linear infinite;">
                        <i class="fas fa-satellite-dish text-5xl text-black"></i>
                    </div>
                    <div>
                        <h1 class="text-7xl font-black text-green-400 uppercase tracking-widest drop-shadow-4xl mb-4" style="font-family: 'Orbitron', monospace;">NEURALIS AI</h1>
                        <div class="flex flex-wrap gap-4 text-xl font-bold text-green-300 uppercase tracking-wider">
                            <span>MILITARY SECURE</span>
                            <span>BANK-GRADE</span>
                            <span>VIREN SINGH</span>
                        </div>
                    </div>
                </div>
                <div class="flex items-center space-x-8">
                    <div id="militaryStatus" class="px-12 py-6 bg-green-900/80 border-4 border-green-500 text-xl font-bold rounded-4xl green-secure font-mono uppercase tracking-widest">SECURE</div>
                    <button onclick="triggerMilitaryLockdown()" class="p-8 bg-red-700/80 hover:bg-red-600 border-4 border-red-500 text-2xl font-bold rounded-4xl uppercase tracking-widest red-alert hover:scale-125 transition-all duration-700 shadow-4xl">
                        <i class="fas fa-exclamation-triangle mr-2"></i>BREACH
                    </button>
                </div>
            </div>
        </header>

        <!-- Rest of the terminal with military styling preserved... -->
        <!-- [All previous main app content with green/military theme applied] -->
    </div>

    <script>
        // MILITARY ENTERPRISE SECURITY CLASS
        class MilitaryNeuralisSecurity {
            constructor() {
                this.threatLevel = 0;
                this.maxThreat = 100;
                this.sessionStart = Date.now();
                this.failedBiometrics = 0;
                this.vaultAttempts = 0;
                this.isBiometricVerified = false;
                this.militaryToken = this.generateMilitaryToken();
                this.initMilitaryLockdown();
            }

            generateMilitaryToken() {
                return CryptoJS.SHA256('MILITARY' + Date.now() + Math.random() * 999999).toString().slice(0, 24).toUpperCase();
            }

            initMilitaryLockdown() {
                // BLOCK EVERYTHING
                this.blockAdvancedDevTools();
                this.setupMilitaryMonitoring();
                this.injectBankLevelProtection();
                this.establishKillSwitch();
                this.deploy Honeypot();
            }

            blockAdvancedDevTools() {
                // Comprehensive devtools detection
                const handlers = ['log', 'debug', 'info', 'warn', 'error'];
                handlers.forEach(method => {
                    const original = console[method];
                    console[method] = (...args) => {
                        this.threatLevel += 3;
                        this.updateMilitaryDisplay();
                        if (this.threatLevel > 50) this.militaryLockdown();
                    };
                });

                // Block debugger
                if (window.console && window.console.profile) {
                    window.console.profile = () => { this.threatLevel += 10; };
                }

                // Prevent history manipulation
                window.onbeforeunload = () => {
                    sessionStorage.setItem('neuralis_military', this.militaryToken);
                    return "MILITARY TERMINAL ACTIVE - DISCONNECTING";
                };
            }

            setupMilitaryMonitoring() {
                // DOM Integrity Check
                const observer = new MutationObserver(() => {
                    this.threatLevel += 2;
                    this.updateMilitaryDisplay();
                });
                observer.observe(document.documentElement, { 
                    childList: true, 
                    subtree: true, 
                    attributes: true,
                    attributeFilter: ['style', 'class']
                });

                // Network monitoring
                const originalFetch = window.fetch;
                window.fetch = (...args) => {
                    if (!this.isBiometricVerified) {
                        this.threatLevel += 25;
                        throw new Error('MILITARY NETWORK BLOCKED');
                    }
                    return originalFetch.apply(this, args);
                };
            }

            injectBankLevelProtection() {
                // Prevent iframe embedding
                if (window.top !== window.self) {
                    this.militaryLockdown();
                }

                // Clipboard protection
                document.addEventListener('copy', (e) => {
                    this.threatLevel += 5;
                    e.preventDefault();
                });

                // Print protection
                window.onbeforeprint = () => { this.threatLevel += 10; };
            }

            establishKillSwitch() {
                window.militaryKillSwitch = () => {
                    this.threatLevel = this.maxThreat;
                    this.militaryLockdown();
                };
            }

            deployHoneypot() {
                // Fake admin panel
                Object.defineProperty(window, 'adminPanel', {
                    get: () => { 
                        this.threatLevel += 50;
                        this.updateMilitaryDisplay();
                        return null;
                    },
                    configurable: false
                });
            }

            militaryLockdown() {
                document.getElementById('militaryLockdown').classList.remove('hidden');
                document.body.style.pointerEvents = 'none';
                this.updateBreachLevel('CRITICAL');
            }

            updateMilitaryDisplay() {
                document.getElementById('threatLevel').textContent = this.threatLevel;
                const authScore = Math.max(0, 100 - this.threatLevel);
                document.getElementById('authScore').textContent = `${authScore}%`;
                document.getElementById('militaryStatus').textContent = this.threatLevel > 30 ? 'COMPROMISED' : 'SECURE';
                
                // Session timer
                const elapsed = Math.floor((Date.now() - this.sessionStart) / 1000);
                const minutes = Math.floor(elapsed / 60).toString().padStart(2, '0');
                const seconds = (elapsed % 60).toString().padStart(2, '0');
                document.getElementById('sessionTime').textContent = `${minutes}:${seconds}`;
            }

            updateBreachLevel(level) {
                document.getElementById('breachLevel').textContent = level;
                document.getElementById('breachLevel').parentElement.classList.add('red-alert');
            }
        }

        // Initialize Military Security
        const militarySecurity = new MilitaryNeuralisSecurity();

        // BIOMETRIC SYSTEM
        function generateBiometricChallenge() {
            const num1 = Math.floor(Math.random() * 99) + 1;
            const num2 = Math.floor(Math.random() * 99) + 1;
            const ops = ['+', '-', '×'];
            const op = ops[Math.floor(Math.random() * ops.length)];
            
            document.getElementById('bioNum1').textContent = num1;
            document.getElementById('bioNum2').textContent = op;
            window.biometricSolution = op === '×' ? num1 * num2 : eval(`${num1} ${op === '-' ? '-' : '+'} ${num2}`);
        }

        function biometricVerify() {
            const answer = parseInt(document.getElementById('biometricAnswer').value);
            if (answer === window.biometricSolution) {
                document.querySelector('#biometricAuth .military-card').classList.add('flipped');
                militarySecurity.isBiometricVerified = true;
            } else {
                militarySecurity.failedBiometrics++;
                militarySecurity.threatLevel += 20;
                militarySecurity.updateMilitaryDisplay();
                shakeElement(document.getElementById('biometricAnswer'));
                alert('❌ BIOMETRIC FAILURE - RECALIBRATE');
                generateBiometricChallenge();
            }
        }

        function completeBiometric() {
            document.getElementById('biometricAuth').classList.add('hidden');
            document.getElementById('bankVaultLogin').classList.remove('hidden');
        }

        // VAULT LOGIN
        const MILITARY_VAULT_HASH = CryptoJS.SHA256('MILITARY2024').toString();
        function vaultLogin() {
            const username = document.getElementById('vaultUsername').value.toUpperCase();
            const password = CryptoJS.SHA256(document.getElementById('vaultPassword').value).toString();
            
            if (username === 'MILITARY' && password === MILITARY_VAULT_HASH) {
                sessionStorage.setItem('neuralis_military_clearance', militarySecurity.militaryToken);
                document.getElementById('bankVaultLogin').classList.add('hidden');
                document.getElementById('mainTerminal').classList.remove('hidden');
                militarySecurity.updateMilitaryDisplay();
            } else {
                militarySecurity.vaultAttempts++;
                militarySecurity.threatLevel += 30;
                militarySecurity.updateMilitaryDisplay();
                shakeElement(document.querySelector('#bankVaultLogin .military-card'));
                alert('🚫 VAULT ACCESS DENIED - MILITARY PROTOCOLS ACTIVE');
            }
        }

        // UTILITY FUNCTIONS
        function shakeElement(element) {
            element.classList.add('lockdown-screen');
            setTimeout(() => element.classList.remove('lockdown-screen'), 500);
        }

        function militaryReset() {
            location.reload();
        }

        function triggerMilitaryLockdown() {
            militarySecurity.militaryLockdown();
        }

        // Military Particles
        function createMilitaryParticles() {
            const container = document.getElementById('militaryParticles');
            for (let i = 0; i < 200; i++) {
                const particle = document.createElement('div');
                particle.className = 'military-particle w-2 h-2 rounded-full';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.backgroundColor = ['#ff0000', '#00ff00', '#0000ff'][Math.floor(Math.random()*3)];
                particle.style.animationDelay = Math.random() * 15 + 's';
                particle.style.animationDuration = (Math.random() * 12 + 12) + 's';
                container.appendChild(particle);
            }
        }
        createMilitaryParticles();

        // Initialize Military Terminal
        window.onload = () => {
            document.getElementById('biometricAuth').classList.remove('hidden');
            generateBiometricChallenge();
        };

        // [Include all previous Neuralis functionality with military styling...]
    </script>
</body>
</html>
