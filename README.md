<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultra Synth Studio Pro</title>
    <style>
        :root {
            --bg: #050507;
            --panel: #12121a;
            --accent: #00f2ff;
            --white-key: linear-gradient(to bottom, #eee, #fff);
            --black-key: linear-gradient(to bottom, #222, #444);
        }

        body {
            background-color: var(--bg);
            color: #fff;
            font-family: 'Segoe UI', sans-serif;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        .header {
            width: 100%;
            padding: 20px;
            background: var(--panel);
            display: flex;
            justify-content: space-around;
            align-items: center;
            border-bottom: 2px solid #222;
            box-shadow: 0 5px 20px rgba(0,0,0,0.5);
        }

        .logo { font-weight: bold; font-size: 1.5rem; letter-spacing: 3px; color: var(--accent); }

        select {
            background: #1a1a25;
            color: white;
            border: 1px solid var(--accent);
            padding: 10px 20px;
            border-radius: 5px;
            font-size: 1rem;
            cursor: pointer;
        }

        .main-stage {
            flex: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            width: 100%;
            background: radial-gradient(circle, #1a1a2e 0%, #050507 100%);
        }

        .keyboard-scroll {
            width: 95%;
            overflow-x: auto;
            padding: 40px 0;
            scrollbar-width: thin;
            scrollbar-color: var(--accent) #111;
        }

        .keyboard {
            display: flex;
            position: relative;
            margin: 0 auto;
            width: max-content;
        }

        .key {
            width: 50px;
            height: 280px;
            background: var(--white-key);
            border: 1px solid #000;
            border-radius: 0 0 8px 8px;
            cursor: pointer;
            z-index: 1;
            transition: 0.1s;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            padding-bottom: 15px;
            color: #333;
            font-size: 0.8rem;
            font-weight: bold;
            user-select: none;
        }

        .key.black {
            width: 34px;
            height: 170px;
            background: var(--black-key);
            margin-left: -17px;
            margin-right: -17px;
            z-index: 2;
            color: #fff;
            border: 1px solid #000;
        }

        .key:active, .key.active {
            background: var(--accent) !important;
            transform: translateY(5px);
            box-shadow: 0 0 20px var(--accent);
        }

        .status { margin: 15px; color: #666; font-size: 0.9rem; }
    </style>
</head>
<body>

<div class="header">
    <div class="logo">GEMINI_SYNTH v3</div>
    <select id="inst-select">
        <option value="piano">🎹 Grand Piano (Modelado)</option>
        <option value="violao">🎸 Violão de Nylon</option>
        <option value="guitarra">🎸 Guitarra Drive</option>
        <option value="baixo">🎸 Baixo Ativo</option>
        <option value="contrabaixo">🎻 Contra Baixo Jazz</option>
        <option value="trompete">🎺 Trompete Brass</option>
        <option value="sanfona">🪗 Sanfona Master</option>
        <option value="kalimba">💎 Kalimba Crystal</option>
    </select>
</div>

<div class="main-stage">
    <div class="keyboard-scroll">
        <div id="keyboard" class="keyboard"></div>
    </div>
</div>

<div class="status">48 Notas | 4 Oitavas (C1 - C5) | Use o Mouse ou Toque</div>

<script>
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    
    // Compressor Master para evitar distorção
    const masterLimiter = audioCtx.createDynamicsCompressor();
    masterLimiter.connect(audioCtx.destination);

    const keyboard = document.getElementById('keyboard');
    const select = document.getElementById('inst-select');

    // Mapeamento de 4 oitavas
    const noteNames = ['C', 'C#', 'D', 'D#', 'E', 'F', 'F#', 'G', 'G#', 'A', 'A#', 'B'];
    const notes = [];
    for (let o = 1; o <= 4; o++) {
        noteNames.forEach(name => {
            const freq = 440 * Math.pow(2, (notes.length - 33) / 12);
            notes.push({ n: name + o, f: freq, b: name.includes('#') });
        });
    }
    notes.push({ n: 'C5', f: 523.25, b: false });

    function createUI() {
        keyboard.innerHTML = '';
        notes.forEach(note => {
            const btn = document.createElement('div');
            btn.className = note.b ? 'key black' : 'key';
            btn.innerHTML = `<span>${note.n}</span>`;
            btn.onmousedown = (e) => { e.preventDefault(); play(note.f, btn); };
            keyboard.appendChild(btn);
        });
    }

    function play(freq, element) {
        if (audioCtx.state === 'suspended') audioCtx.resume();
        const inst = select.value;
        const now = audioCtx.currentTime;
        
        element.classList.add('active');
        setTimeout(() => element.classList.remove('active'), 150);

        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        const filter = audioCtx.createBiquadFilter();

        osc.connect(filter);
        filter.connect(gain);
        gain.connect(masterLimiter);

        filter.type = "lowpass";

        // --- ENGENHARIA DE SOM ---
        switch(inst) {
            case 'piano':
                osc.type = 'triangle';
                filter.frequency.setValueAtTime(2000, now);
                filter.frequency.exponentialRampToValueAtTime(500, now + 1);
                gain.gain.setValueAtTime(0, now);
                gain.gain.linearRampToValueAtTime(0.8, now + 0.01);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 2);
                break;
            case 'violao':
                osc.type = 'sawtooth';
                filter.frequency.value = 1200;
                gain.gain.setValueAtTime(0.6, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 1.5);
                break;
            case 'guitarra':
                osc.type = 'sawtooth';
                filter.type = "bandpass";
                filter.frequency.value = freq * 1.5;
                gain.gain.setValueAtTime(0.4, now);
                gain.gain.linearRampToValueAtTime(0.3, now + 0.8);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 1.2);
                break;
            case 'baixo':
                osc.type = 'sine';
                filter.frequency.value = 400;
                gain.gain.setValueAtTime(0.8, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 1.5);
                break;
            case 'contrabaixo':
                osc.type = 'triangle';
                gain.gain.setValueAtTime(0.7, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 2);
                break;
            case 'trompete':
                osc.type = 'sawtooth';
                filter.frequency.value = 3000;
                gain.gain.setValueAtTime(0, now);
                gain.gain.linearRampToValueAtTime(0.6, now + 0.1); // Soprou
                gain.gain.exponentialRampToValueAtTime(0.1, now + 1);
                break;
            case 'sanfona':
                osc.type = 'square';
                filter.frequency.value = 2500;
                gain.gain.setValueAtTime(0, now);
                gain.gain.linearRampToValueAtTime(0.4, now + 0.1);
                gain.gain.linearRampToValueAtTime(0.3, now + 1);
                gain.gain.linearRampToValueAtTime(0.01, now + 1.5);
                break;
            case 'kalimba':
                osc.type = 'sine';
                gain.gain.setValueAtTime(0.8, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.6);
                break;
        }

        osc.frequency.setValueAtTime(freq, now);
        osc.start(now);
        osc.stop(now + 2.5);
    }

    createUI();
</script>
</body>
</html>
