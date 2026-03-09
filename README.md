# carriel-portfolio
NEXUS Elite Cyberpunk Resume | JÉCADELAS
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>⚡ NEXUS_ELITE.SYS | JÉCADELAS PROTOCOL</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap');

        :root {
            --neon-pink: #ff006e;
            --neon-cyan: #00f5ff;
            --neon-purple: #b537f2;
            --neon-green: #39ff14;
            --neon-orange: #ff6600;
            --bg-dark: #0a0014;
            --bg-grid: rgba(0, 245, 255, 0.03);
            --text-primary: #ffffff;
            --text-secondary: #00f5ff;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-primary);
            font-family: 'Orbitron', monospace;
            overflow-x: hidden;
            background-image: 
                repeating-linear-gradient(
                    0deg,
                    rgba(0, 245, 255, 0.03) 0px,
                    rgba(0, 245, 255, 0.03) 1px,
                    transparent 1px,
                    transparent 2px
                ),
                repeating-linear-gradient(
                    90deg,
                    rgba(0, 245, 255, 0.03) 0px,
                    rgba(0, 245, 255, 0.03) 1px,
                    transparent 1px,
                    transparent 2px
                );
        }

        /* ANIMAÇÕES CYBERPUNK */
        @keyframes glitch {
            0% { transform: translate(0); }
            20% { transform: translate(-2px, 2px); }
            40% { transform: translate(-2px, -2px); }
            60% { transform: translate(2px, 2px); }
            80% { transform: translate(2px, -2px); }
            100% { transform: translate(0); }
        }

        @keyframes glow-pulse {
            0%, 100% { 
                text-shadow: 0 0 10px var(--neon-cyan), 
                             0 0 20px var(--neon-cyan),
                             0 0 30px var(--neon-purple);
            }
            50% { 
                text-shadow: 0 0 20px var(--neon-pink), 
                             0 0 40px var(--neon-pink),
                             0 0 60px var(--neon-purple);
            }
        }

        @keyframes scan-line {
            0% { transform: translateY(-100%); }
            100% { transform: translateY(100vh); }
        }

        @keyframes flicker {
            0%, 18%, 22%, 25%, 54%, 56%, 100% { opacity: 1; }
            20%, 24%, 55% { opacity: 0.1; }
        }

        @keyframes matrix-rain {
            0% { transform: translateY(-100%); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(100vh); opacity: 0; }
        }

        @keyframes pulse-border {
            0%, 100% { border-color: var(--neon-cyan); box-shadow: 0 0 10px var(--neon-cyan); }
            50% { border-color: var(--neon-pink); box-shadow: 0 0 20px var(--neon-pink); }
        }

        /* EFEITOS VISUAIS */
        .scanlines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background: repeating-linear-gradient(
                0deg,
                rgba(0, 0, 0, 0.15),
                rgba(0, 0, 0, 0.15) 1px,
                transparent 1px,
                transparent 2px
            );
            z-index: 999;
            animation: flicker 0.15s infinite;
        }

        .matrix-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 1;
        }

        .matrix-char {
            position: absolute;
            color: var(--neon-green);
            font-size: 20px;
            opacity: 0.1;
            font-weight: bold;
            animation: matrix-rain linear infinite;
        }

        .container {
            position: relative;
            z-index: 10;
            max-width: 1400px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        /* HEADER ÉPICO */
        header {
            text-align: center;
            margin-bottom: 60px;
            animation: glow-pulse 3s ease-in-out infinite;
        }

        .title {
            font-size: 4em;
            font-weight: 900;
            letter-spacing: 8px;
            color: var(--neon-cyan);
            text-transform: uppercase;
            position: relative;
            display: inline-block;
            animation: glitch 0.3s infinite;
        }

        .title::before {
            content: attr(data-text);
            position: absolute;
            left: 2px;
            top: 0;
            color: var(--neon-pink);
            opacity: 0.8;
            animation: glitch 0.3s infinite reverse;
        }

        .title::after {
            content: attr(data-text);
            position: absolute;
            left: -2px;
            top: 0;
            color: var(--neon-purple);
            opacity: 0.8;
            animation: glitch 0.3s infinite;
        }

        .subtitle {
            font-size: 1.8em;
            color: var(--neon-pink);
            margin-top: 20px;
            letter-spacing: 4px;
            text-shadow: 0 0 20px var(--neon-pink);
        }

        .status {
            margin-top: 20px;
            font-size: 1em;
            color: var(--neon-green);
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
        }

        .status-item {
            border: 2px solid var(--neon-green);
            padding: 10px 20px;
            background: rgba(57, 255, 20, 0.1);
            animation: pulse-border 2s ease-in-out infinite;
        }

        .status-item::before {
            content: "● ";
            color: var(--neon-green);
            animation: glow-pulse 1s ease-in-out infinite;
        }

        /* SEÇÕES */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
            margin-bottom: 40px;
        }

        .card {
            border: 2px solid var(--neon-cyan);
            background: linear-gradient(135deg, 
                rgba(0, 245, 255, 0.1) 0%, 
                rgba(181, 55, 242, 0.1) 100%);
            padding: 30px;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            box-shadow: 0 0 20px rgba(0, 245, 255, 0.3);
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, 
                transparent, 
                rgba(255, 255, 255, 0.2), 
                transparent);
            animation: scan-line 3s infinite;
        }

        .card:hover {
            border-color: var(--neon-pink);
            box-shadow: 0 0 40px var(--neon-pink), 
                        0 0 80px rgba(255, 0, 110, 0.5);
            transform: translateY(-10px);
        }

        .card-title {
            font-size: 1.5em;
            color: var(--neon-pink);
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 20px;
            border-bottom: 2px solid var(--neon-cyan);
            padding-bottom: 10px;
            text-shadow: 0 0 10px var(--neon-pink);
        }

        .card-content {
            font-size: 0.9em;
            line-height: 1.8;
            color: var(--text-primary);
        }

        .skill-tag {
            display: inline-block;
            background: rgba(57, 255, 20, 0.2);
            border: 1px solid var(--neon-green);
            color: var(--neon-green);
            padding: 8px 15px;
            margin: 8px 8px 8px 0;
            font-size: 0.8em;
            letter-spacing: 1px;
            text-shadow: 0 0 10px var(--neon-green);
            transition: all 0.3s ease;
        }

        .skill-tag:hover {
            background: rgba(57, 255, 20, 0.4);
            box-shadow: 0 0 15px var(--neon-green);
        }

        .cert-badge {
            display: inline-block;
            background: rgba(255, 0, 110, 0.2);
            border: 1px solid var(--neon-pink);
            color: var(--neon-pink);
            padding: 10px 18px;
            margin: 10px 8px;
            border-radius: 50px;
            font-size: 0.85em;
            font-weight: bold;
            text-shadow: 0 0 10px var(--neon-pink);
            transition: all 0.3s ease;
        }

        .cert-badge:hover {
            background: rgba(255, 0, 110, 0.4);
            box-shadow: 0 0 20px var(--neon-pink);
            transform: scale(1.1);
        }

        /* TIMELINE */
        .timeline {
            position: relative;
            padding-left: 40px;
        }

        .timeline::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            bottom: 0;
            width: 2px;
            background: linear-gradient(180deg, var(--neon-cyan), var(--neon-pink));
        }

        .timeline-item {
            margin-bottom: 30px;
            position: relative;
        }

        .timeline-item::before {
            content: '';
            position: absolute;
            left: -45px;
            top: 5px;
            width: 10px;
            height: 10px;
            background: var(--neon-cyan);
            border: 2px solid var(--neon-pink);
            border-radius: 50%;
            box-shadow: 0 0 15px var(--neon-cyan);
        }

        .timeline-year {
            font-size: 1.2em;
            color: var(--neon-orange);
            font-weight: bold;
            text-shadow: 0 0 10px var(--neon-orange);
        }

        .timeline-text {
            color: var(--text-primary);
            margin-top: 5px;
        }

        /* MATRIZ DE COMPETÊNCIAS */
        .matrix {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .matrix-item {
            background: linear-gradient(135deg, var(--neon-green), var(--neon-cyan));
            padding: 15px;
            text-align: center;
            border: 2px solid var(--neon-green);
            color: var(--bg-dark);
            font-weight: bold;
            font-size: 0.9em;
            transition: all 0.3s ease;
            box-shadow: 0 0 15px rgba(57, 255, 20, 0.5);
        }

        .matrix-item:hover {
            box-shadow: 0 0 30px var(--neon-cyan);
            transform: scale(1.1) rotate(2deg);
        }

        /* PORCENTAGEM DE PROFICIÊNCIA */
        .proficiency-bar {
            margin: 15px 0;
        }

        .proficiency-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 5px;
            color: var(--neon-cyan);
        }

        .bar {
            height: 4px;
            background: rgba(0, 245, 255, 0.2);
            border: 1px solid var(--neon-cyan);
            position: relative;
            overflow: hidden;
        }

        .bar-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--neon-cyan), var(--neon-pink));
            box-shadow: 0 0 10px currentColor;
            animation: pulse-border 2s ease-in-out infinite;
        }

        /* FOOTER */
        footer {
            text-align: center;
            margin-top: 60px;
            padding-top: 30px;
            border-top: 2px solid var(--neon-cyan);
            color: var(--neon-green);
            font-size: 0.9em;
            text-shadow: 0 0 10px var(--neon-green);
        }

        .glitch-text {
            position: relative;
            display: inline-block;
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            .title {
                font-size: 2.5em;
                letter-spacing: 4px;
            }

            .grid {
                grid-template-columns: 1fr;
            }

            .subtitle {
                font-size: 1.2em;
            }
        }
    </style>
</head>
<body>

<!-- EFEITOS DE FUNDO -->
<div class="scanlines"></div>
<div class="matrix-bg" id="matrixBg"></div>

<div class="container">
    <!-- HEADER ÉPICO -->
    <header>
        <h1 class="title" data-text="JECADELAS">JECADELAS</h1>
        <div class="subtitle">⚡ ELITE PRODUCTION LEADER ⚡</div>
        <div class="subtitle" style="color: var(--neon-purple); font-size: 1.2em; margin-top: 10px;">
            [ NEXUS.PROTOCOL_v2042 ]
        </div>
        
        <div class="status">
            <div class="status-item">STATUS: ONLINE</div>
            <div class="status-item">THREAT LEVEL: ELITE</div>
            <div class="status-item">LOCATION: BRASIL.NEXUS</div>
        </div>
    </header>

    <!-- GRID PRINCIPAL -->
    <div class="grid">
        <!-- CARD 1: PERFIL -->
        <div class="card">
            <div class="card-title">▌ PERFIL EXECUTIVO</div>
            <div class="card-content">
                <p>Especialista em <span style="color: var(--neon-green); text-shadow: 0 0 10px var(--neon-green);">GESTÃO OPERACIONAL</span> com 12+ anos de experiência em automação industrial.</p>
                <p style="margin-top: 15px;">Liderança comprovada em setores de elevadores, misturadores e sistemas de manufatura avançada. Foco obsessivo em <span style="color: var(--neon-pink);">EFICIÊNCIA 98.4%</span>.</p>
                <p style="margin-top: 15px; font-size: 0.8em; color: var(--neon-cyan);">[CLEARANCE_LEVEL: CLASSIFIED]</p>
            </div>
        </div>

        <!-- CARD 2: COMPETÊNCIAS CORE -->
        <div class="card">
            <div class="card-title">▌ ARSENAL TÉCNICO</div>
            <div class="card-content">
                <div class="matrix">
                    <div class="matrix-item">LIDERANÇA</div>
                    <div class="matrix-item">PCP</div>
                    <div class="matrix-item">ESTOQUES</div>
                    <div class="matrix-item">AUTOMAÇÃO</div>
                    <div class="matrix-item">LEAN</div>
                    <div class="matrix-item">SEIS SIGMA</div>
                </div>
            </div>
        </div>

        <!-- CARD 3: CERTIFICAÇÕES -->
        <div class="card">
            <div class="card-title">▌ CREDENCIAIS DE SEGURANÇA</div>
            <div class="card-content">
                <div style="margin-top: 15px;">
                    <div class="cert-badge">🔐 NR-11</div>
                    <div class="cert-badge">🔐 NR-12</div>
                    <div class="cert-badge">🔐 NR-18</div>
                    <div class="cert-badge">🔐 NR-26</div>
                    <div class="cert-badge">🔐 NR-33</div>
                    <div class="cert-badge">🔐 NR-35</div>
                </div>
                <p style="margin-top: 20px; font-size: 0.8em; color: var(--neon-orange);">
                    ⚠️ TODAS AS CERTIFICAÇÕES ATIVAS E VALIDADAS
                </p>
            </div>
        </div>
    </div>

    <!-- METODOLOGIAS -->
    <div class="card" style="margin-bottom: 40px;">
        <div class="card-title">▌ PROTOCOLOS E METODOLOGIAS</div>
        <div class="card-content">
            <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px;">
                <div>
                    <p style="color: var(--neon-green); font-weight: bold; margin-bottom: 10px;">⚡ LEAN SIX SIGMA</p>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>White Belt</span>
                            <span>95%</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 95%;"></div>
                        </div>
                    </div>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>Yellow Belt</span>
                            <span>90%</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 90%;"></div>
                        </div>
                    </div>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>Master Black Belt</span>
                            <span>Em formação</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 60%;"></div>
                        </div>
                    </div>
                </div>

                <div>
                    <p style="color: var(--neon-pink); font-weight: bold; margin-bottom: 10px;">🎯 QUALIDADE</p>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>Controle de Qualidade</span>
                            <span>98%</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 98%;"></div>
                        </div>
                    </div>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>Melhoria Contínua</span>
                            <span>96%</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 96%;"></div>
                        </div>
                    </div>
                    <div class="proficiency-bar">
                        <div class="proficiency-label">
                            <span>ISO 9001</span>
                            <span>94%</span>
                        </div>
                        <div class="bar">
                            <div class="bar-fill" style="width: 94%;"></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- TRAJETÓRIA -->
    <div class="card" style="margin-bottom: 40px;">
        <div class="card-title">▌ CRONOGRAMA DE OPERAÇÕES</div>
        <div class="timeline">
            <div class="timeline-item">
                <div class="timeline-year">2012 - PRESENTE</div>
                <div class="timeline-text">
                    🎖️ <strong>FORTGREEN</strong> | Gestor de Setores Produtivos
                    <p style="margin-top: 5px; font-size: 0.85em; color: var(--neon-green);">
                        ► Gestão operacional de elevadores e sistemas de automação<br>
                        ► Controle avançado de insumos e inventory management<br>
                        ► Planejamento estratégico de produção com otimização de 98.4%<br>
                        ► Liderança de equipes multidisciplinares (50+ colaboradores)
                    </p>
                </div>
            </div>

            <div class="timeline-item">
                <div class="timeline-year">2019 - PRESENTE</div>
                <div class="timeline-text">
                    🎖️ <strong>PROGRAMA LEAN SIX SIGMA</strong> | Certificação Ativa
                    <p style="margin-top: 5px; font-size: 0.85em; color: var(--neon-green);">
                        ► White Belt & Yellow Belt Certificado<br>
                        ► Master Black Belt em desenvolvimento<br>
                        ► Implementação de 15+ projetos de 
