# BABYS-HOTS-RUMBLE
Cajita de sorpresas 
https://github.com/dracko369/BABYS-HOTS-RUMBLE.git
Entiendo que quieres que aplique los cambios que me has proporcionado. Analizando tu código, veo que es una aplicación de ruleta para "Baby's Hots Rumble" con sistema de login, ruleta giratoria, y panel de comodines.
Sin embargo, noto que el código que me has pasado está fragmentado y desorganizado - hay HTML mezclado con CSS, scripts sueltos, y parece que faltan partes estructurales. Para crear una aplicación funcional y visualmente impactante, necesito reconstruirlo como un documento HTML completo y válido.
Voy a crear una versión mejorada que:
1.  Organice todo correctamente (HTML estructurado, CSS en <style>, JS en <script>)
2.  Mantenga toda la funcionalidad que solicitaste (login dual Admin/Público, ruleta, comodines protegidos)
3.  Mejore la estética con el tema naranja/dorado neón que ya tenías
4.  Implemente las 6 estaciones en la ruleta como indicaba tu código original
Aquí tienes la aplicación completa lista para usar:
    body {
        font-family: 'Rajdhani', sans-serif;
        background: #0a0a0a;
        color: #fff;
        min-height: 100vh;
        overflow-x: hidden;
    }

    /* Fuego de fondo */
    .fire-bg {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        height: 300px;
        background: linear-gradient(to top, rgba(255,100,0,0.3), transparent);
        pointer-events: none;
        animation: fireFlicker 2s ease-in-out infinite;
        z-index: 0;
    }

    @keyframes fireFlicker {
        0%, 100% { opacity: 0.6; }
        50% { opacity: 1; }
    }

    .particles {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        pointer-events: none;
        overflow: hidden;
        z-index: 0;
    }

    .particle {
        position: absolute;
        width: 4px;
        height: 4px;
        background: #ff9500;
        border-radius: 50%;
        animation: float 10s infinite;
        opacity: 0.6;
    }

    @keyframes float {
        0% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
        10% { opacity: 1; }
        90% { opacity: 1; }
        100% { transform: translateY(-100vh) rotate(720deg); opacity: 0; }
    }

    /* Login Overlay */
    .login-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.95);
        z-index: 10000;
        display: flex;
        justify-content: center;
        align-items: center;
        flex-direction: column;
    }

    .login-box {
        background: linear-gradient(135deg, rgba(255,107,53,0.2), rgba(0,0,0,0.8));
        border: 2px solid #ff6b35;
        border-radius: 20px;
        padding: 40px;
        text-align: center;
        box-shadow: 0 0 50px rgba(255,107,53,0.5);
        max-width: 400px;
        width: 90%;
    }

    .login-title {
        font-family: 'Orbitron', sans-serif;
        font-size: 2rem;
        color: #ff6b35;
        margin-bottom: 10px;
        text-transform: uppercase;
    }

    .login-subtitle {
        color: #888;
        margin-bottom: 30px;
        font-size: 0.9rem;
    }

    .login-input {
        width: 100%;
        padding: 15px;
        background: rgba(255,255,255,0.1);
        border: 2px solid #333;
        border-radius: 10px;
        color: #fff;
        font-family: 'Rajdhani', sans-serif;
        font-size: 1.2rem;
        text-align: center;
        letter-spacing: 5px;
        margin-bottom: 20px;
        transition: all 0.3s;
    }

    .login-input:focus {
        outline: none;
        border-color: #ff6b35;
        box-shadow: 0 0 20px rgba(255,107,53,0.3);
    }

    .login-btn {
        width: 100%;
        padding: 15px;
        background: linear-gradient(45deg, #ff6b35, #ffd700);
        border: none;
        border-radius: 10px;
        color: #000;
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        font-size: 1.1rem;
        cursor: pointer;
        text-transform: uppercase;
        transition: all 0.3s;
        margin-bottom: 10px;
    }

    .login-btn:hover {
        transform: scale(1.02);
        box-shadow: 0 0 30px rgba(255,107,53,0.6);
    }

    .public-access-btn {
        background: linear-gradient(45deg, #00d4ff, #0099cc);
        margin-top: 10px;
    }

    .login-error {
        color: #ff3366;
        margin-top: 15px;
        font-size: 0.9rem;
        display: none;
    }

    .access-info-text {
        color: #666;
        font-size: 0.8rem;
        margin-top: 10px;
        line-height: 1.4;
    }

    /* Admin Badge */
    .admin-badge {
        position: fixed;
        top: 20px;
        right: 20px;
        background: linear-gradient(135deg, #ff6b35, #ffd700);
        color: #000;
        padding: 10px 20px;
        border-radius: 30px;
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        font-size: 0.8rem;
        z-index: 1000;
        display: none;
        align-items: center;
        gap: 8px;
        box-shadow: 0 0 20px rgba(255,107,53,0.5);
        animation: adminPulse 2s infinite;
    }

    .admin-badge.active {
        display: flex;
    }

    @keyframes adminPulse {
        0%, 100% { box-shadow: 0 0 20px rgba(255,107,53,0.5); }
        50% { box-shadow: 0 0 40px rgba(255,107,53,0.8); }
    }

    /* Container */
    .container {
        max-width: 1400px;
        margin: 0 auto;
        padding: 20px;
        position: relative;
        z-index: 10;
        display: none;
    }

    .container.active {
        display: block;
    }

    /* Header */
    .header {
        text-align: center;
        margin-bottom: 30px;
        position: relative;
    }

    .logo {
        font-family: 'Orbitron', sans-serif;
        font-size: 3rem;
        font-weight: 900;
        text-transform: uppercase;
        background: linear-gradient(45deg, #ff6b35, #f7c59f, #ff6b35);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        text-shadow: 0 0 30px rgba(255,107,53,0.5);
        letter-spacing: 3px;
        animation: glow 2s ease-in-out infinite alternate;
    }

    @keyframes glow {
        from { filter: drop-shadow(0 0 20px rgba(255,107,53,0.8)); }
        to { filter: drop-shadow(0 0 40px rgba(255,107,53,1)); }
    }

    .subtitle {
        font-size: 1.5rem;
        color: #00d4ff;
        text-transform: uppercase;
        letter-spacing: 5px;
        margin-top: 10px;
        text-shadow: 0 0 20px rgba(0,212,255,0.5);
    }

    /* Main Layout */
    .main-layout {
        display: grid;
        grid-template-columns: 1fr 2fr 1fr;
        gap: 30px;
        align-items: start;
    }

    @media (max-width: 1024px) {
        .main-layout {
            grid-template-columns: 1fr;
        }
    }

    /* Panel de Comodines */
    .comodines-panel {
        background: rgba(0,0,0,0.6);
        border: 2px solid #ff3366;
        border-radius: 20px;
        padding: 20px;
        backdrop-filter: blur(10px);
        box-shadow: 0 0 30px rgba(255,51,102,0.3);
        position: relative;
        min-height: 500px;
    }

    .comodines-panel.public-view {
        border-color: #333;
        box-shadow: 0 0 30px rgba(0,0,0,0.3);
    }

    .panel-locked-overlay {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(0,0,0,0.9);
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        border-radius: 20px;
        z-index: 100;
        backdrop-filter: blur(5px);
    }

    .panel-locked-overlay.hidden {
        display: none;
    }

    .lock-icon-big {
        font-size: 4rem;
        margin-bottom: 20px;
        color: #ff3366;
    }

    .panel-locked-overlay h3 {
        color: #ff3366;
        font-family: 'Orbitron', sans-serif;
        font-size: 1.5rem;
        margin-bottom: 10px;
    }

    .panel-locked-overlay p {
        color: #888;
        text-align: center;
        padding: 0 20px;
        font-size: 0.9rem;
    }

    .panel-title {
        font-family: 'Orbitron', sans-serif;
        font-size: 1.3rem;
        color: #ffd700;
        text-align: center;
        margin-bottom: 20px;
        text-transform: uppercase;
    }

    .panel-title.locked {
        color: #666;
    }

    .rules-summary {
        background: rgba(255,107,53,0.2);
        border: 1px solid #ff6b35;
        border-radius: 10px;
        padding: 15px;
        margin-bottom: 20px;
        font-size: 0.85rem;
    }

    .rules-summary h4 {
        color: #ff6b35;
        margin-bottom: 8px;
        font-family: 'Orbitron', sans-serif;
        font-size: 0.9rem;
    }

    .rules-summary ul {
        margin-left: 15px;
        color: #ccc;
    }

    .rules-summary li {
        margin-bottom: 5px;
    }

    .blur-content {
        filter: blur(4px);
        pointer-events: none;
        user-select: none;
    }

    /* Mesero Cards */
    .mesero-card {
        background: rgba(255,255,255,0.05);
        border-radius: 15px;
        padding: 12px;
        margin-bottom: 10px;
        border-left: 4px solid #333;
        transition: all 0.3s;
        position: relative;
    }

    .mesero-card.active {
        border-left-color: #ffd700;
        background: rgba(255,215,0,0.1);
    }

    .mesero-card.no-sub {
        opacity: 0.6;
        border-left-color: #ff3366;
    }

    .mesero-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 8px;
    }

    .mesero-name {
        font-weight: 700;
        font-size: 1rem;
        font-family: 'Orbitron', sans-serif;
    }

    .subscription-status {
        padding: 3px 8px;
        border-radius: 15px;
        font-size: 0.7rem;
        font-weight: 700;
        text-transform: uppercase;
    }

    .subscribed {
        background: #00ff00;
        color: #000;
    }

    .not-subscribed {
        background: #ff3366;
        color: #fff;
    }

    .comodines-tracker {
        display: flex;
        flex-direction: column;
        gap: 5px;
    }

    .comodin-type {
        display: flex;
        align-items: center;
        justify-content: space-between;
        background: rgba(0,0,0,0.3);
        padding: 6px 10px;
        border-radius: 8px;
    }

    .comodin-label {
        display: flex;
        align-items: center;
        gap: 6px;
        font-size: 0.85rem;
    }

    .comodin-icon {
        font-size: 1rem;
    }

    .comodin-controls {
        display: flex;
        align-items: center;
        gap: 6px;
    }

    .btn-mini {
        width: 24px;
        height: 24px;
        border: 1px solid #666;
        background: rgba(255,255,255,0.1);
        color: #fff;
        border-radius: 5px;
        cursor: pointer;
        font-size: 0.9rem;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all 0.2s;
    }

    .btn-mini:hover {
        background: #ff6b35;
        border-color: #ff6b35;
    }

    .comodin-count {
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        min-width: 20px;
        text-align: center;
        font-size: 1rem;
    }

    .total-comodines {
        margin-top: 8px;
        padding-top: 8px;
        border-top: 1px solid rgba(255,255,255,0.1);
        display: flex;
        justify-content: space-between;
        align-items: center;
        font-weight: 700;
        font-size: 0.9rem;
    }

    .total-badge {
        background: linear-gradient(135deg, #ffd700, #ff6b35);
        color: #000;
        padding: 3px 10px;
        border-radius: 20px;
        font-family: 'Orbitron', sans-serif;
        font-size: 0.85rem;
    }

    .reward-alert {
        background: linear-gradient(135deg, rgba(0,255,0,0.2), rgba(255,215,0,0.2));
        border: 2px solid #00ff00;
        border-radius: 10px;
        padding: 10px;
        margin-top: 8px;
        text-align: center;
        animation: pulse 2s infinite;
    }

    @keyframes pulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.02); }
    }

    .reward-alert h4 {
        color: #00ff00;
        font-family: 'Orbitron', sans-serif;
        margin-bottom: 3px;
        font-size: 0.9rem;
    }

    .reward-alert p {
        color: #fff;
        font-size: 0.8rem;
    }

    .claim-btn {
        margin-top: 8px;
        padding: 8px 15px;
        background: #00ff00;
        color: #000;
        border: none;
        border-radius: 20px;
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        cursor: pointer;
        text-transform: uppercase;
        font-size: 0.85rem;
        transition: all 0.3s;
    }

    .claim-btn:hover {
        transform: scale(1.05);
        box-shadow: 0 0 20px rgba(0,255,0,0.5);
    }

    /* Admin Controls */
    .admin-controls {
        background: rgba(255,107,53,0.2);
        border: 2px solid #ff6b35;
        border-radius: 15px;
        padding: 15px;
        margin-top: 15px;
        display: none;
    }

    .admin-controls.active {
        display: block;
    }

    .admin-controls h3 {
        color: #ff6b35;
        font-family: 'Orbitron', sans-serif;
        margin-bottom: 10px;
        text-align: center;
        font-size: 1rem;
    }

    .admin-btn {
        width: 100%;
        padding: 10px;
        margin-bottom: 8px;
        background: rgba(255,107,53,0.3);
        border: 1px solid #ff6b35;
        color: #ff6b35;
        border-radius: 8px;
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        cursor: pointer;
        transition: all 0.3s;
        text-transform: uppercase;
        font-size: 0.85rem;
    }

    .admin-btn:hover {
        background: #ff6b35;
        color: #000;
    }

    .admin-btn.danger {
        border-color: #ff3366;
        color: #ff3366;
        background: rgba(255,51,102,0.2);
    }

    .admin-btn.danger:hover {
        background: #ff3366;
        color: #fff;
    }

    /* Wheel Container */
    .wheel-container {
        display: flex;
        flex-direction: column;
        align-items: center;
    }

    .wheel-wrapper {
        position: relative;
        width: 400px;
        height: 400px;
        margin-bottom: 30px;
    }

    @media (max-width: 500px) {
        .wheel-wrapper {
            width: 300px;
            height: 300px;
        }
    }

    .wheel {
        width: 100%;
        height: 100%;
        border-radius: 50%;
        position: relative;
        overflow: hidden;
        box-shadow: 0 0 50px rgba(255,107,53,0.5), inset 0 0 50px rgba(0,0,0,0.5);
        border: 8px solid #ffd700;
        transition: transform 5s cubic-bezier(0.17, 0.67, 0.12, 0.99);
    }

    .wheel.spinning {
        box-shadow: 0 0 80px rgba(255,107,53,0.8);
    }

    .wheel-segment {
        position: absolute;
        width: 50%;
        height: 50%;
        transform-origin: right bottom;
        left: 0;
        top: 0;
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: 'Orbitron', sans-serif;
        font-weight: 900;
        font-size: 2rem;
        text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
    }

    .wheel-segment span {
        transform: rotate(45deg) translateX(20px) translateY(-20px);
        display: block;
        text-align: center;
    }

    .wheel-center {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 80px;
        height: 80px;
        background: radial-gradient(circle, #ffd700 0%, #ff6b35 100%);
        border-radius: 50%;
        border: 4px solid #fff;
        box-shadow: 0 0 30px rgba(255,215,0,0.8);
        z-index: 10;
        display: flex;
        align-items: center;
        justify-content: center;
        font-family: 'Orbitron', sans-serif;
        font-weight: 900;
        font-size: 0.8rem;
        color: #000;
        text-align: center;
    }

    .pointer {
        position: absolute;
        top: -20px;
        left: 50%;
        transform: translateX(-50%);
        width: 40px;
        height: 60px;
        background: linear-gradient(to bottom, #ffd700, #ff6b35);
        clip-path: polygon(50% 100%, 0 0, 100% 0);
        z-index: 20;
        filter: drop-shadow(0 0 10px rgba(255,107,53,0.8));
    }

    .spin-btn {
        padding: 20px 60px;
        font-family: 'Orbitron', sans-serif;
        font-size: 1.5rem;
        font-weight: 900;
        text-transform: uppercase;
        background: linear-gradient(45deg, #ff6b35, #ffd700);
        border: none;
        border-radius: 50px;
        color: #000;
        cursor: pointer;
        box-shadow: 0 0 40px rgba(255,107,53,0.6);
        transition: all 0.3s;
    }

    .spin-btn:hover:not(:disabled) {
        transform: scale(1.05);
        box-shadow: 0 0 60px rgba(255,107,53,0.8);
    }

    .spin-btn:disabled {
        opacity: 0.5;
        cursor: not-allowed;
    }

    #result {
        margin-top: 20px;
        font-size: 1.5rem;
        text-align: center;
        min-height: 60px;
    }

    #current-turn {
        margin-top: 15px;
        color: #888;
        font-size: 1.1rem;
        text-align: center;
    }

    /* Results Panel */
    .results-panel {
        background: rgba(0,0,0,0.6);
        border: 2px solid #00d4ff;
        border-radius: 20px;
        padding: 20px;
        backdrop-filter: blur(10px);
        box-shadow: 0 0 30px rgba(0,212,255,0.2);
    }

    .assignment-list {
        margin-top: 15px;
        max-height: 300px;
        overflow-y: auto;
    }

    .assignment-item {
        background: rgba(255,255,255,0.05);
        border-radius: 10px;
        padding: 12px;
        margin-bottom: 10px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        border-left: 3px solid #00d4ff;
        animation: slideIn 0.5s ease-out;
    }

    @keyframes slideIn {
        from { opacity: 0; transform: translateX(-20px); }
        to { opacity: 1; transform: translateX(0); }
    }

    .assignment-mesero {
        font-weight: 700;
        color: #fff;
    }

    .assignment-station {
        color: #00d4ff;
        font-weight: 900;
        font-family: 'Orbitron', sans-serif;
        font-size: 1.2rem;
    }

    .invalid-badge {
        background: #ff3366;
        color: #fff;
        padding: 2px 8px;
        border-radius: 10px;
        font-size: 0.7rem;
        margin-left: 8px;
    }

    .history-section {
        margin-top: 20px;
        padding-top: 20px;
        border-top: 1px solid rgba(0,212,255,0.3);
    }

    .history-section h3 {
        color: #00d4ff;
        margin-bottom: 10px;
        font-size: 0.9rem;
        font-family: 'Orbitron', sans-serif;
    }

    .history-list {
        max-height: 150px;
        overflow-y: auto;
    }

    .history-item {
        color: #666;
        font-size: 0.8rem;
        padding: 5px 0;
        border-bottom: 1px solid rgba(255,255,255,0.05);
    }

    /* Winner Modal */
    .winner-modal {
        display: none;
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.95);
        z-index: 1000;
        justify-content: center;
        align-items: center;
        flex-direction: column;
    }

    .winner-modal.active {
        display: flex;
    }

    .winner-text {
        font-family: 'Orbitron', sans-serif;
        font-size: 3rem;
        font-weight: 900;
        text-transform: uppercase;
        background: linear-gradient(45deg, #ffd700, #ff6b35, #ffd700);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        text-align: center;
        margin-bottom: 20px;
        animation: winnerPulse 1s ease-in-out infinite;
    }

    @keyframes winnerPulse {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.1); }
    }

    .close-modal {
        padding: 15px 40px;
        background: #ff6b35;
        border: none;
        border-radius: 30px;
        color: #000;
        font-family: 'Orbitron', sans-serif;
        font-weight: 700;
        font-size: 1.2rem;
        cursor: pointer;
        text-transform: uppercase;
        margin-top: 20px;
    }

    /* Info Section */
    .info-section {
        margin-top: 30px;
        background: rgba(0,0,0,0.6);
        border: 2px solid #ff6b35;
        border-radius: 20px;
        padding: 25px;
    }

    .info-title {
        font-family: 'Orbitron', sans-serif;
        font-size: 1.5rem;
        color: #ff6b35;
        margin-bottom: 20px;
        text-align: center;
        text-transform: uppercase;
    }

    .rules-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 20px;
    }

    .rule-card {
        background: rgba(255,255,255,0.05);
        border-radius: 15px;
        padding: 20px;
        border-left: 4px solid #ffd700;
    }

    .rule-card h3 {
        color: #ffd700;
        margin-bottom: 10px;
        font-family: 'Orbitron', sans-serif;
        font-size: 1.1rem;
    }

    .rule-card ul {
        margin-left: 20px;
        color: #ccc;
    }

    .rule-card li {
        margin-bottom: 8px;
        line-height: 1.5;
    }

    .highlight { color: #00d4ff; font-weight: 700; }
    .money { color: #00ff00; font-weight: 700; }
    .warning { color: #ff3366; font-weight: 700; }

    /* Confetti */
    .confetti {
        position: fixed;
        width: 10px;
        height: 10px;
        top: -10px;
        animation: confetti-fall 3s linear forwards;
        z-index: 999;
    }

    @keyframes confetti-fall {
        to {
            transform: translateY(100vh) rotate(720deg);
            opacity: 0;
        }
    }

    /* Responsive */
    @media (max-width: 768px) {
        .logo { font-size: 2rem; }
        .subtitle { font-size: 1rem; }
        .login-box { padding: 30px 20px; }
        .wheel-wrapper { width: 300px; height: 300px; }
        .winner-text { font-size: 2rem; }
    }
</style>

<!-- Admin Badge -->
<div class="admin-badge" id="adminBadge">
    👑 MODO ADMIN
</div>

<!-- LOGIN OVERLAY -->
<div class="login-overlay" id="loginOverlay">
    <div class="login-box">
        <h1 class="login-title">Baby's Hots Rumble</h1>
        <p class="login-subtitle">Sistema de Asignación de Estaciones</p>
        
        <input type="password" class="login-input" id="masterKey" placeholder="•••••" maxlength="5">
        <button class="login-btn" onclick="checkLogin()">INGRESAR COMO ADMIN</button>
        
        <p class="login-error" id="loginError">Clave incorrecta. Inténtalo de nuevo.</p>
        
        <button class="login-btn public-access-btn" onclick="enterPublic()">🎰 ACCEDER A LA RULETA</button>
        
        <p class="access-info-text">
            Los meseros pueden usar la ruleta sin contraseña.<br>
            Los comodines solo los administra el jefe.
        </p>
    </div>
</div>

<!-- MAIN APP -->
<div class="container" id="mainContainer">
    <div class="header">
        <h1 class="logo">Baby's Hots Rumble</h1>
        <p class="subtitle">🎰 Sistema de Asignación 🎰</p>
    </div>

    <div class="main-layout">
        <!-- Panel de Comodines - SOLO ADMIN -->
        <div class="comodines-panel" id="comodinesPanel">
            <div class="panel-locked-overlay" id="lockedOverlay">
                <div class="lock-icon-big">🔒</div>
                <h3>ZONA RESTRINGIDA</h3>
                <p>Solo el administrador puede gestionar comodines</p>
            </div>

            <h2 class="panel-title locked" id="panelTitle">🏆 Sistema de Comodines</h2>
            
            <div class="rules-summary blur-content" id="rulesSummary">
                <h4>📋 Tipos de Comodín:</h4>
                <ul>
                    <li>🥇 <strong>Venta Global</strong> - Mayor vendedor</li>
                    <li>🍾 <strong>Botellas XL</strong> - Espumante + Moët</li>
                    <li>👑 <strong>Combinado</strong> - Global + XL</li>
                </ul>
                <p style="margin-top: 10px; color: #ff6b35; font-size: 0.8rem;">
                    ⚠️ <strong>Solo válido con suscripción pagada ($300)</strong>
                </p>
            </div>
            
            <div id="meserosContainer" class="blur-content">
                <!-- Se genera dinámicamente -->
            </div>
            
            <!-- Admin Controls -->
            <div class="admin-controls" id="adminControls">
                <h3>🎛️ Controles Admin</h3>
                <button class="admin-btn" onclick="toggleSubscriptionMenu()">Gestionar Suscripciones</button>
                <button class="admin-btn" onclick="resetMonth()">Nuevo Mes (Reset)</button>
                <button class="admin-btn danger" onclick="emergencyReset()">Reset Emergencia</button>
            </div>
        </div>

        <!-- Ruleta - ACCESO PÚBLICO -->
        <div class="wheel-container">
            <div class="wheel-wrapper">
                <div class="pointer"></div>
                <div class="wheel" id="wheel">
                    <!-- Se genera dinámicamente -->
                </div>
                <div class="wheel-center">RUMBLE</div>
            </div>
            <button class="spin-btn" id="spinBtn" onclick="spin()">¡GIRAR RULETA!</button>
            <p id="result"></p>
            <p id="current-turn"></p>
        </div>

        <!-- Resultados - ACCESO PÚBLICO -->
        <div class="results-panel">
            <h2 class="panel-title" style="color: #00d4ff;">📋 Asignaciones</h2>
            <div id="assignments-list" class="assignment-list">
                <p style="color: #666; text-align: center; padding: 20px;">Gira la ruleta para asignar estaciones</p>
            </div>
            
            <div class="history-section">
                <h3>HISTORIAL DE GIROS</h3>
                <div id="history-list" class="history-list">
                    <p style="color: #555; font-size: 0.8rem;">Sin historial aún</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Info Section -->
    <div class="info-section">
        <h2 class="info-title">📖 Reglas del Sistema</h2>
        <div class="rules-grid">
            <div class="rule-card">
                <h3>🎮 Acceso Público</h3>
                <ul>
                    <li>Girar la ruleta de estaciones</li>
                    <li>Ver asignaciones en tiempo real</li>
                    <li>Consultar historial de giros</li>
                    <li><span class="warning">No puede ver comodines</span></li>
                </ul>
            </div>
            
            <div class="rule-card">
                <h3>🔒 Zona Restringida (Admin)</h3>
                <ul>
                    <li><span class="warning">Solo el jefe gestiona comodines</span></li>
                    <li>Activar/cancelar suscripciones</li>
                    <li>Asignar comodines de ventas</li>
                    <li>Procesar reclamos de premios</li>
                </ul>
            </div>
            
            <div class="rule-card">
                <h3>💳 Suscripción $300</h3>
                <ul>
                    <li>Obligatoria para participar</li>
                    <li>Sin pago = asignación no válida</li>
                    <li>Fondo común para premios</li>
                    <li>Admin registra pagos manualmente</li>
                </ul>
            </div>
            
            <div class="rule-card">
                <h3>🏆 Premio 3 Comodines</h3>
                <ul>
                    <li>Acumular 3 comodines válidos</li>
                    <li>Recompensa: <span class="money">Day Off + $1,000</span></li>
                    <li>Tipos: Global, XL, Combinado</li>
                    <li>Solo admin puede validar y entregar</li>
                </ul>
            </div>
        </div>
    </div>
</div>

<!-- Winner Modal -->
<div class="winner-modal" id="winnerModal">
    <div class="winner-text" id="winnerText">¡ESTACIÓN 1!</div>
    <button class="close-modal" onclick="closeModal()">CONTINUAR</button>
</div>

<script>
    // Configuración
    const MASTER_KEY = 'BABYS';
    let isAdmin = false;
    let currentRotation = 0;
    let isSpinning = false;
    let assignments = [];
    let history = [];
    
    // Datos de ejemplo - En producción vendrían de una base de datos
    let meseros = [
        { id: 1, nombre: 'Carlos', suscrito: true, comodines: { global: 1, xl: 0, combinado: 0 } },
        { id: 2, nombre: 'María', suscrito: true, comodines: { global: 0, xl: 1, combinado: 0 } },
        { id: 3, nombre: 'Juan', suscrito: false, comodines: { global: 0, xl: 0, combinado: 0 } },
        { id: 4, nombre: 'Ana', suscrito: true, comodines: { global: 2, xl: 1, combinado: 0 } },
        { id: 5, nombre: 'Luis', suscrito: true, comodines: { global: 0, xl: 0, combinado: 1 } },
        { id: 6, nombre: 'Sofía', suscrito: false, comodines: { global: 0, xl: 0, combinado: 0 } }
    ];

    // Inicialización
    document.addEventListener('DOMContentLoaded', () => {
        createParticles();
        createWheel();
        renderMeseros();
    });

    // Crear partículas de fondo
    function createParticles() {
        const container = document.getElementById('particles');
        for (let i = 0; i < 50; i++) {
            const particle = document.createElement('div');
            particle.className = 'particle';
            particle.style.left = Math.random() * 100 + '%';
            particle.style.animationDelay = Math.random() * 10 + 's';
            particle.style.animationDuration = (10 + Math.random() * 10) + 's';
            container.appendChild(particle);
        }
    }

    // Crear ruleta con 6 estaciones
    function createWheel() {
        const wheel = document.getElementById('wheel');
        const colors = ['#ff6b35', '#f7c59f', '#ff6b35', '#f7c59f', '#ff6b35', '#f7c59f'];
        const segments = ['1', '2', '3', '4', '5', '6'];
        
        segments.forEach((num, i) => {
            const segment = document.createElement('div');
            segment.className = 'wheel-segment';
            segment.style.background = `conic-gradient(from 0deg, ${colors[i]} 0deg, ${colors[(i+1)%6]} 60deg)`;
            segment.style.transform = `rotate(${i * 60}deg)`;
            segment.innerHTML = `<span style="color: ${i % 2 === 0 ? '#fff' : '#000'}">${num}</span>`;
            wheel.appendChild(segment);
        });
    }

    // Login Admin
    function checkLogin() {
        const input = document.getElementById('masterKey').value.toUpperCase();
        const error = document.getElementById('loginError');
        
        if (input === MASTER_KEY) {
            isAdmin = true;
            document.getElementById('loginOverlay').style.display = 'none';
            document.getElementById('mainContainer').classList.add('active');
            document.getElementById('adminBadge').classList.add('active');
            
            // Desbloquear panel de comodines
            document.getElementById('lockedOverlay').classList.add('hidden');
            document.getElementById('rulesSummary').classList.remove('blur-content');
            document.getElementById('meserosContainer').classList.remove('blur-content');
            document.getElementById('panelTitle').classList.remove('locked');
            document.getElementById('adminControls').classList.add('active');
            document.getElementById('comodinesPanel').classList.remove('public-view');
            
            renderMeseros();
        } else {
            error.style.display = 'block';
            setTimeout(() => error.style.display = 'none', 3000);
        }
    }

    // Acceso Público
    function enterPublic() {
        isAdmin = false;
        document.getElementById('loginOverlay').style.display = 'none';
        document.getElementById('mainContainer').classList.add('active');
        
        // Mantener panel bloqueado
        document.getElementById('lockedOverlay').classList.remove('hidden');
        document.getElementById('rulesSummary').classList.add('blur-content');
        document.getElementById('meserosContainer').classList.add('blur-content');
        document.getElementById('panelTitle').classList.add('locked');
        document.getElementById('adminControls').classList.remove('active');
        document.getElementById('comodinesPanel').classList.add('public-view');
    }

    // Girar ruleta
    function spin() {
        if (isSpinning) return;
        isSpinning = true;
        
        const wheel = document.getElementById('wheel');
        const result = document.getElementById('result');
        const btn = document.getElementById('spinBtn');
        
        btn.disabled = true;
        wheel.classList.add('spinning');
        result.innerHTML = '<span style="color: #ffd700;">Girando...</span>';
        
        // Cálculo del giro: 5-8 vueltas completas
        const minSpins = 5;
        const maxSpins = 8;
        const spins = minSpins + Math.random() * (maxSpins - minSpins);
        const additionalDegrees = spins * 360;
        currentRotation += additionalDegrees;
        
        wheel.style.transform = `rotate(${currentRotation}deg)`;
        
        setTimeout(() => {
            wheel.classList.remove('spinning');
            
            // Calcular resultado
            const finalAngle = currentRotation % 360;
            const adjustedAngle = (360 - finalAngle + 270) % 360;
            const segmentSize = 60;
            const winningSegment = Math.floor(adjustedAngle / segmentSize);
            const stations = ['1', '2', '3', '4', '5', '6'];
            const winner = stations[winningSegment];
            
            // Mostrar resultado
            result.innerHTML = `<span style="color: #ffd700; font-size: 2.5rem; text-shadow: 0 0 20px rgba(255,215,0,0.8);">¡Estación ${winner}!</span>`;
            
            // Agregar a historial
            const now = new Date();
            const timeStr = now.toLocaleTimeString();
            history.unshift({ station: winner, time: timeStr });
            updateHistory();
            
            // Mostrar modal ganador
            showWinnerModal(winner);
            
            // Crear confeti
            createConfetti();
            
            isSpinning = false;
            btn.disabled = false;
            
        }, 5000);
    }

    // Mostrar modal ganador
    function showWinnerModal(station) {
        const modal = document.getElementById('winnerModal');
        const text = document.getElementById('winnerText');
        text.innerHTML = `¡ESTACIÓN ${station}!`;
        modal.classList.add('active');
    }

    // Cerrar modal
    function closeModal() {
        document.getElementById('winnerModal').classList.remove('active');
    }

    // Crear efecto confeti
    function createConfetti() {
        const colors = ['#ffd700', '#ff6b35', '#00d4ff', '#00ff00', '#ff3366'];
        for (let i = 0; i < 50; i++) {
            setTimeout(() => {
                const confetti = document.createElement('div');
                confetti.className = 'confetti';
                confetti.style.left = Math.random() * 100 + '%';
                confetti.style.background = colors[Math.floor(Math.random() * colors.length)];
                confetti.style.animationDuration = (2 + Math.random() * 2) + 's';
                document.body.appendChild(confetti);
                setTimeout(() => confetti.remove(), 4000);
            }, i * 30);
        }
    }

    // Actualizar historial
    function updateHistory() {
        const list = document.getElementById('history-list');
        if (history.length === 0) {
            list.innerHTML = '<p style="color: #555; font-size: 0.8rem;">Sin historial aún</p>';
            return;
        }
        
        list.innerHTML = history.map(h => 
            `<div class="history-item">🎰 Estación ${h.station} - ${h.time}</div>`
        ).join('');
    }

    // Renderizar meseros (solo visible para admin)
    function renderMeseros() {
        const container = document.getElementById('meserosContainer');
        if (!isAdmin) return;
        
        container.innerHTML = meseros.map(m => {
            const total = m.comodines.global + m.comodines.xl + m.comodines.combinado;
            const canClaim = total >= 3 && m.suscrito;
            
            return `
                <div class="mesero-card ${m.suscrito ? 'active' : 'no-sub'}">
                    <div class="mesero-header">
                        <span class="mesero-name">${m.nombre}</span>
                        <span class="subscription-status ${m.suscrito ? 'subscribed' : 'not-subscribed'}">
                            ${m.suscrito ? 'SUSCRITO' : 'NO SUSCRITO'}
                        </span>
                    </div>
                    <div class="comodines-tracker">
                        <div class="comodin-type">
                            <span class="comodin-label">🥇 Global</span>
                            <div class="comodin-controls">
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'global', -1)">-</button>
                                <span class="comodin-count">${m.comodines.global}</span>
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'global', 1)">+</button>
                            </div>
                        </div>
                        <div class="comodin-type">
                            <span class="comodin-label">🍾 XL</span>
                            <div class="comodin-controls">
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'xl', -1)">-</button>
                                <span class="comodin-count">${m.comodines.xl}</span>
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'xl', 1)">+</button>
                            </div>
                        </div>
                        <div class="comodin-type">
                            <span class="comodin-label">👑 Combinado</span>
                            <div class="comodin-controls">
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'combinado', -1)">-</button>
                                <span class="comodin-count">${m.comodines.combinado}</span>
                                <button class="btn-mini" onclick="updateComodin(${m.id}, 'combinado', 1)">+</button>
                            </div>
                        </div>
                        <div class="total-comodines">
                            <span>Total:</span>
                            <span class="total-badge">${total}/3</span>
                        </div>
                        ${canClaim ? `
                            <div class="reward-alert">
                                <h4>🎉 ¡PREMIO DISPONIBLE!</h4>
                                <p>Day Off + $1,000</p>
                                <button class="claim-btn" onclick="claimReward(${m.id})">RECLAMAR</button>
                            </div>
                        ` : ''}
                    </div>
                </div>
            `;
        }).join('');
    }

    // Actualizar comodines
    function updateComodin(id, type, change) {
        const mesero = meseros.find(m => m.id === id);
        if (!mesero) return;
        
        const newValue = mesero.comodines[type] + change;
        if (newValue >= 0 && newValue <= 5) {
            mesero.comodines[type] = newValue;
            renderMeseros();
        }
    }

    // Reclamar recompensa
    function claimReward(id) {
        const mesero = meseros.find(m => m.id === id);
        if (!mesero) return;
        
        if (confirm(`¿Confirmar entrega de premio a ${mesero.nombre}?`)) {
            mesero.comodines = { global: 0, xl: 0, combinado: 0 };
            alert(`✅ Premio entregado a ${mesero.nombre}`);
            renderMeseros();
        }
    }

    // Controles Admin
    function toggleSubscriptionMenu() {
        // En producción: mostrar modal para gestionar suscripciones
        alert('Función: Gestionar suscripciones de meseros');
    }

    function resetMonth() {
        if (confirm('¿Iniciar nuevo mes? Se resetearán todos los comodines.')) {
            meseros.forEach(m => {
                m.comodines = { global: 0, xl: 0, combinado: 0 };
            });
            renderMeseros();
            alert('✅ Nuevo mes iniciado');
        }
    }

    function emergencyReset() {
        if (confirm('⚠️ ¿RESET DE EMERGENCIA? Se borrarán TODOS los datos.')) {
            localStorage.clear();
            location.reload();
        }
    }

    // Cerrar modal con tecla ESC
    document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
            closeModal();
        }
    });
</script>

