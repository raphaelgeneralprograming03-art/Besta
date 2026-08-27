<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Tríade - Simulação 1: Besta Blindada (Defesa Terrestre)</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body, html {
            width: 100%; height: 100%; overflow: hidden;
            background-color: #050000;
            font-family: Arial, sans-serif;
        }
        canvas { display: block; position: absolute; top: 0; left: 0; z-index: 1; }
        #hud {
            position: absolute; top: 15px; left: 15px; z-index: 10;
            color: #ffaa00; background: rgba(10, 5, 0, 0.9);
            padding: 15px; border-radius: 5px; border: 1px solid #ffaa00;
            font-size: 12px; line-height: 1.5; pointer-events: none; min-width: 350px;
        }
        #hud h1 { font-size: 13px; margin-bottom: 8px; color: #fff; text-transform: uppercase; border-bottom: 1px solid #ffaa00; padding-bottom: 3px;}
        .system-on { color: #00ffcc; font-weight: bold; }
    </style>
</head>
<body>

    <canvas id="defenseCanvas"></canvas>

    <div id="hud">
        <h1>IA AutoNav - Defesa Civil Planetária</h1>
        <div>VEÍCULO: <span style="color: #fff; font-weight: bold;">Besta Blindada Pesada (Solo)</span></div>
        <div>AMEAÇA DETECTADA: <span style="color: #ff3333; font-weight: bold;">Terremoto Catastrófico + Erupção Vulcânica</span></div>
        <br>
        <div>[MHD] ESCUDO MAGNÉTICO: <span class="system-on">Retendo Magma (100%)</span></div>
        <div>[SAMS] PIEZOELÉTRICOS: <span class="system-on">Anulando Ondas Sísmicas da Terra</span></div>
        <div>[SROS] MALHA DE DADOS: <span class="system-on">Sincronizando Solo em Tempo Real</span></div>
    </div>

    <script>
        window.onload = function() {
            const canvas = document.getElementById('defenseCanvas');
            const ctx = canvas.getContext('2d');

            canvas.width = window.innerWidth > 0 ? window.innerWidth : 800;
            canvas.height = window.innerHeight > 0 ? window.innerHeight : 600;

            let time = 0;

            // Ondas de choque do Terremoto
            const shockwaves = [];
            
            // Fragmentos de lava disparados pelo vulcão
            const lavaProjectiles = [];

            function draw() {
                // Fundo escuro simulando o céu tomado por cinzas vulcânicas
                ctx.fillStyle = "#150500";
                ctx.fillRect(0, 0, canvas.width, canvas.height);

                time += 0.02;

                const groundY = canvas.height * 0.75;
                const centerX = canvas.width * 0.5;

                // 1. DESENHAR O VULCÃO EM ERUPÇÃO (Lado Esquerdo)
                ctx.fillStyle = "#331100";
                ctx.beginPath();
                ctx.moveTo(0, groundY);
                ctx.lineTo(canvas.width * 0.25, groundY - 180);
                ctx.lineTo(canvas.width * 0.35, groundY);
                ctx.closePath();
                ctx.fill();

                // Boca do vulcão brilhando (Magma)
                ctx.fillStyle = "#ff3300";
                ctx.beginPath();
                ctx.arc(canvas.width * 0.25, groundY - 180, 20, 0, Math.PI * 2);
                ctx.fill();

                // Gerador automático de partículas de lava do vulcão
                if (Math.random() < 0.15) {
                    lavaProjectiles.push({
                        x: canvas.width * 0.25,
                        y: groundY - 180,
                        vx: 4 + Math.random() * 6,
                        vy: -8 - Math.random() * 8,
                        r: 3 + Math.random() * 5
                    });
                }

                // 2. DESENHAR AS RACHADURAS E ONDAS DO TERREMOTOS NO SOLO
                ctx.fillStyle = "#221105";
                ctx.fillRect(0, groundY, canvas.width, canvas.height - groundY);

                // Desenha falhas geológicas tremendo (Efeito SAMS medindo o terremoto)
                let tremor = Math.sin(time * 50) * 3; // Vibração violenta do solo
                ctx.strokeStyle = "#442211";
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.moveTo(0, groundY + tremor);
                ctx.lineTo(canvas.width, groundY + tremor);
                ctx.stroke();

                // Ondas de choque sísmicas correndo pelo chão
                if (Math.random() < 0.05) {
                    shockwaves.push({ x: 0, r: 10 });
                }

                ctx.strokeStyle = "rgba(255, 68, 0, 0.4)";
                ctx.lineWidth = 2;
                for (let i = shockwaves.length - 1; i >= 0; i--) {
                    let s = shockwaves[i];
                    s.x += 5; // Onda corre para a direita
                    ctx.beginPath();
                    ctx.arc(s.x, groundY, s.r, 0, Math.PI, true);
                    ctx.stroke();
                    s.r += 2;
                    if (s.x > canvas.width) shockwaves.splice(i, 1);
                }

                // 3. MOVIMENTAR E DESENHAR AS BOLAS DE LAVA RETIDAS PELO ESCUDO
                for (let i = lavaProjectiles.length - 1; i >= 0; i--) {
                    let p = lavaProjectiles[i];
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vy += 0.2; // Gravidade puxando a lava para baixo

                    // Desenha o fragmento incandescente
                    ctx.fillStyle = "#ff6600";
                    ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();

                    // Distância até o escudo da Besta Blindada
                    let dist = Math.sqrt((p.x - centerX) * (p.x - centerX) + (p.y - (groundY - 30)) * (p.y - (groundY - 30)));
                    
                    // Colisão com o Escudo MHD/SAMS (Raio de 120 pixels ao redor da besta)
                    if (dist < 120) {
                        // A inteligência da Tríade vaporiza ou repele o impacto da lava
                        lavaProjectiles.splice(i, 1);
                    }

                    if (p.y > canvas.height) lavaProjectiles.splice(i, 1);
                }

                // 4. ATIVAÇÃO DA TRÍADE PELA BESTA BLINDADA (Centro da Tela)
                // Cúpula do Escudo MHD (Campo magnético de contenção térmica)
                let shieldPulse = 110 + Math.sin(time * 10) * 5;
                ctx.strokeStyle = "rgba(0, 255, 204, 0.4)";
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.arc(centerX, groundY - 10, shieldPulse, Math.PI, 0); // Escudo em formato de domo
                ctx.stroke();

                // Chão protegido pelo SAMS (Anulação cinemática - O solo sob a besta fica estático)
                ctx.fillStyle = "rgba(0, 255, 204, 0.15)";
                ctx.fillRect(centerX - shieldPulse, groundY, shieldPulse * 2, 15);
                ctx.strokeStyle = "#00ffcc";
                ctx.strokeRect(centerX - shieldPulse, groundY, shieldPulse * 2, 15);

                // Lasers SROS escaneando as frequências das falhas tectônicas
                ctx.strokeStyle = "rgba(0, 255, 238, 0.3)";
                ctx.lineWidth = 1;
                ctx.beginPath(); ctx.moveTo(centerX, groundY - 20); ctx.lineTo(canvas.width * 0.25, groundY - 180); ctx.stroke();
                ctx.beginPath(); ctx.moveTo(centerX, groundY - 20); ctx.lineTo(canvas.width * 0.1, groundY); ctx.stroke();
                ctx.beginPath(); ctx.moveTo(centerX, groundY - 20); ctx.lineTo(canvas.width * 0.9, groundY); ctx.stroke();

                // 5. DESENHAR A BESTA BLINDADA (No centro protegido)
                // Corpo do Veículo Blindado Pesado
                ctx.fillStyle = "#444455";
                ctx.fillRect(centerX - 35, groundY - 25, 70, 20); // Chassi principal
                ctx.fillStyle = "#222233";
                ctx.fillRect(centerX - 20, groundY - 40, 40, 15); // Torre de Comando

                // Rodas/Esteiras reforçadas
                ctx.fillStyle = "#111115";
                ctx.beginPath(); ctx.arc(centerX - 25, groundY - 5, 8, 0, Math.PI * 2); ctx.fill();
                ctx.beginPath(); ctx.arc(centerX, groundY - 5, 8, 0, Math.PI * 2); ctx.fill();
                ctx.beginPath(); ctx.arc(centerX + 25, groundY - 5, 8, 0, Math.PI * 2); ctx.fill();

                // Emissores dos Sistemas da Tríade (Pequenas antenas brilhando no topo)
                ctx.fillStyle = "#00ffcc";
                ctx.beginPath(); ctx.arc(centerX, groundY - 45, 4, 0, Math.PI * 2); ctx.fill();

                requestAnimationFrame(draw);
            }

            draw();
        };

        window.onresize = function() {
            const canvas = document.getElementById('defenseCanvas');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        };
    </script>
</body>
</html>
