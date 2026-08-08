<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ranking - Votação Streamers</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Montserrat', sans-serif;
        }

        body {
            background-color: #121212;
            color: #ffffff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        /* --- MENU LATERAL (3 TRACINHOS) --- */
        .sidebar-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(4px);
            z-index: 999;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }

        .sidebar-overlay.active {
            opacity: 1;
            pointer-events: auto;
        }

        .sidebar-menu {
            position: fixed;
            top: 0;
            left: -280px;
            width: 280px;
            height: 100vh;
            background: #1e1e24;
            z-index: 1000;
            transition: left 0.3s ease;
            box-shadow: 5px 0 25px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
        }

        .sidebar-menu.active {
            left: 0;
        }

        .sidebar-header {
            padding: 20px;
            background: #141417;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #333;
        }

        .sidebar-header h3 {
            font-size: 1.1rem;
            color: #ffcc00;
        }

        .close-sidebar-btn {
            font-size: 1.2rem;
            color: #aaa;
            cursor: pointer;
        }

        .sidebar-links {
            list-style: none;
            padding: 15px 0;
            display: flex;
            flex-direction: column;
        }

        .sidebar-links li {
            padding: 15px 20px;
            font-size: 0.95rem;
            font-weight: 600;
            color: #ddd;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 12px;
            transition: background 0.2s, color 0.2s;
        }

        .sidebar-links li:hover {
            background: #282830;
            color: #ffcc00;
        }

        .sidebar-links li i {
            font-size: 1.1rem;
            width: 20px;
        }

        /* --- MODAIS (ADM & USER LOGIN) --- */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(8px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            padding: 20px;
        }

        .modal-overlay.hidden {
            display: none !important;
        }

        .modal-box {
            background: #1e1e24;
            border: 2px solid #ffcc00;
            border-radius: 16px;
            padding: 30px 25px;
            width: 100%;
            max-width: 380px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.7);
        }

        .modal-box h3 {
            color: #ffcc00;
            font-size: 1.2rem;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .modal-box p {
            font-size: 0.85rem;
            color: #ccc;
            margin-bottom: 20px;
            line-height: 1.4;
        }

        /* UPLOAD DE PERFIL NO MODAL */
        .avatar-preview-wrapper {
            position: relative;
            width: 80px;
            height: 80px;
            margin: 0 auto 15px;
            cursor: pointer;
        }

        .avatar-preview-img {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            object-fit: cover;
            border: 2px solid #ffcc00;
            background-color: #141417;
        }

        .avatar-preview-overlay {
            position: absolute;
            bottom: 0;
            right: 0;
            background: #ffcc00;
            color: #000;
            border-radius: 50%;
            width: 26px;
            height: 26px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.5);
        }

        .input-group-modal {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 15px;
        }

        .input-group-modal input {
            background: #141417;
            border: 1px solid #444;
            color: #fff;
            padding: 12px;
            border-radius: 8px;
            font-size: 0.9rem;
            outline: none;
            text-align: center;
        }

        .input-group-modal input:focus {
            border-color: #ffcc00;
        }

        .error-message {
            color: #ff4d5e;
            font-size: 0.8rem;
            font-weight: 700;
            display: none;
            margin-top: -5px;
            margin-bottom: 10px;
        }

        .modal-actions {
            display: flex;
            gap: 10px;
        }

        .btn-confirm {
            flex: 1;
            background: #ffcc00;
            color: #000;
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: 800;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-confirm:hover {
            background: #ffe066;
        }

        .btn-cancel {
            flex: 1;
            background: #333;
            color: #fff;
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-cancel:hover {
            background: #444;
        }

        /* --- CONTROLES DO EDITOR (BARRA DE EDIÇÃO) --- */
        .editor-bar {
            width: 100%;
            max-width: 500px;
            background: #1e1e24;
            padding: 12px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #333;
            position: sticky;
            top: 0;
            z-index: 200;
        }

        .editor-bar.hidden {
            display: none !important;
        }

        .editor-bar h2 {
            font-size: 0.95rem;
            color: #ffcc00;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .toggle-btn {
            background: #dc3545;
            color: #fff;
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: 700;
            font-size: 0.85rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: all 0.2s;
        }

        .toggle-btn:hover {
            background: #ff4d5e;
            transform: scale(1.03);
        }

        /* PAINEL DE CONFIGURAÇÕES */
        .settings-panel {
            width: 100%;
            max-width: 500px;
            background: #25252b;
            padding: 15px;
            display: flex;
            flex-direction: column;
            gap: 12px;
            border-bottom: 1px solid #3d3d45;
        }

        .settings-panel.hidden {
            display: none !important;
        }

        .input-group {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .input-group label {
            font-size: 0.75rem;
            color: #aaa;
            font-weight: 600;
            text-transform: uppercase;
        }

        .input-group input {
            background: #141417;
            border: 1px solid #444;
            color: #fff;
            padding: 8px 12px;
            border-radius: 6px;
            font-size: 0.85rem;
            outline: none;
        }

        .input-group input:focus {
            border-color: #ffcc00;
        }

        .add-candidate-btn {
            background: #ffcc00;
            color: #000;
            border: none;
            padding: 10px;
            border-radius: 6px;
            font-weight: 800;
            cursor: pointer;
            margin-top: 5px;
            transition: background 0.2s;
        }

        .add-candidate-btn:hover {
            background: #ffe066;
        }

        /* --- CONTAINER DO SITE SIMULADO --- */
        .site-container {
            width: 100%;
            max-width: 480px;
            background-color: #f7f5e8;
            color: #000000;
            min-height: 100vh;
            box-shadow: 0 0 30px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        /* CABEÇALHO DO SITE */
        .ibest-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 18px;
            background-color: #ffffff;
            border-bottom: 1px solid #e2e0d0;
        }

        .header-menu-btn {
            font-size: 1.4rem;
            color: #111;
            cursor: pointer;
        }

        .ibest-logo {
            width: 42px;
            height: 42px;
            background-color: #ffea00;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .ibest-logo-inner {
            width: 12px;
            height: 20px;
            background-color: #e60000;
            border-radius: 6px;
            position: relative;
        }

        .ibest-logo-inner::after {
            content: '';
            position: absolute;
            bottom: -7px;
            left: 50%;
            transform: translateX(-50%);
            width: 8px;
            height: 6px;
            background-color: #e60000;
            border-radius: 50%;
        }

        /* ÁREA DE LOGIN NO CABEÇALHO (ROBÔ E BOTÃO) */
        .user-auth-area {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .robot-badge {
            width: 38px;
            height: 38px;
            background-color: #1e1e24;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #ffcc00;
            font-size: 1.2rem;
            border: 2px solid #ccc;
            transition: all 0.2s;
            overflow: hidden;
            cursor: pointer;
        }

        .robot-badge img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .robot-badge.logged-in {
            border-color: #28a745;
            color: #28a745;
            background-color: #e8f5e9;
        }

        .btn-header-login {
            background-color: #ffcc00;
            color: #000;
            border: none;
            padding: 6px 12px;
            border-radius: 20px;
            font-weight: 800;
            font-size: 0.75rem;
            cursor: pointer;
            transition: background 0.2s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .btn-header-login:hover {
            background-color: #ffe066;
        }

        .btn-header-login.logged {
            background-color: #dc3545;
            color: #fff;
        }

        /* TÍTULO DA CATEGORIA */
        .category-header {
            text-align: center;
            padding: 25px 15px 15px;
            background-color: #f7f5e8;
        }

        .category-header h1 {
            font-size: 1.45rem;
            font-weight: 900;
            color: #000000;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }

        /* GRID SUPERIOR DE CLASSIFICADOS */
        .classified-section {
            padding: 10px 15px 20px;
            text-align: center;
        }

        .classified-title {
            font-size: 0.85rem;
            font-weight: 800;
            color: #111;
            margin-bottom: 15px;
        }

        .classified-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px 10px;
            justify-items: center;
        }

        .classified-card {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
        }

        .classified-avatar {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            object-fit: cover;
            margin-bottom: 6px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.15);
            background-color: #ddd;
        }

        .classified-name {
            font-size: 0.72rem;
            font-weight: 800;
            color: #000;
            text-align: center;
            line-height: 1.1;
            word-break: break-word;
        }

        /* BANNER VERMELHO DE POSIÇÕES CONGELADAS */
        .frozen-banner {
            background-color: #e60000;
            color: #ffffff;
            text-align: center;
            padding: 18px 15px;
        }

        .frozen-banner h3 {
            font-size: 0.95rem;
            font-weight: 900;
            color: #ffea00;
            text-transform: uppercase;
            margin-bottom: 6px;
            letter-spacing: 0.3px;
        }

        .frozen-banner p {
            font-size: 0.78rem;
            font-weight: 600;
            line-height: 1.35;
        }

        .sub-info-text {
            text-align: center;
            padding: 15px 20px;
            font-size: 0.82rem;
            font-weight: 700;
            color: #111;
            background-color: #ffffff;
            border-bottom: 1px solid #efefef;
        }

        /* BARRA DE PESQUISA */
        .search-wrap {
            padding: 15px 20px;
            background-color: #ffffff;
        }

        .search-input-box {
            position: relative;
            width: 100%;
        }

        .search-input-box input {
            width: 100%;
            padding: 12px 15px 12px 42px;
            border: 1px solid #dcdcdc;
            border-radius: 25px;
            font-size: 0.88rem;
            outline: none;
            background-color: #ffffff;
            color: #333;
        }

        .search-input-box i {
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #e60000;
            font-size: 1rem;
        }

        /* LISTA DO RANKING NUMERADO */
        .ranking-container {
            background-color: #ffffff;
            padding: 10px 20px 40px;
            display: flex;
            flex-direction: column;
            gap: 20px;
            flex: 1;
        }

        .ranking-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            position: relative;
        }

        .row-left {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .rank-number {
            font-size: 1.15rem;
            font-weight: 900;
            color: #000;
            width: 25px;
            text-align: right;
        }

        .avatar-box {
            position: relative;
            width: 65px;
            height: 65px;
        }

        .rank-avatar {
            width: 65px;
            height: 65px;
            border-radius: 50%;
            object-fit: cover;
            box-shadow: 0 2px 8px rgba(0,0,0,0.12);
            background-color: #eee;
        }

        .info-icon {
            position: absolute;
            top: -2px;
            left: -2px;
            background-color: #000;
            color: #fff;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.65rem;
            font-weight: 700;
            border: 1.5px solid #fff;
        }

        .streamer-details {
            display: flex;
            flex-direction: column;
        }

        .streamer-name {
            font-size: 0.95rem;
            font-weight: 800;
            color: #000;
        }

        .vote-count-text {
            font-size: 0.7rem;
            color: #666;
            font-weight: 600;
            margin-top: 2px;
        }

        .vote-action {
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
            background: none;
            border: none;
            outline: none;
        }

        .heart-svg {
            width: 44px;
            height: 44px;
            transition: transform 0.15s ease;
        }

        .vote-action:active .heart-svg {
            transform: scale(1.2);
        }

        /* 1º LUGAR DESTAQUE */
        .ranking-row.top-highlight {
            padding: 8px 10px;
            border-radius: 14px;
            background: linear-gradient(135deg, #fffdf0 0%, #fff7be 100%);
            border: 2px solid #ffcc00;
            box-shadow: 0 4px 14px rgba(255, 204, 0, 0.4);
        }

        .ranking-row.top-highlight .rank-avatar {
            border: 3px solid #ffcc00;
        }

        .ranking-row.top-highlight .rank-number {
            color: #d49b00;
            font-size: 1.3rem;
        }

        .item-editor-controls {
            display: flex;
            gap: 6px;
            margin-top: 5px;
        }

        .mini-btn {
            background: #333;
            color: #fff;
            border: none;
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 0.7rem;
            cursor: pointer;
        }

        .mini-btn.del {
            background: #dc3545;
        }

        .file-upload-label {
            background: #0d6efd;
            color: white;
            padding: 4px 8px;
            border-radius: 4px;
            font-size: 0.7rem;
            cursor: pointer;
        }

        .file-upload-input {
            display: none;
        }

        .hidden-search {
            display: none !important;
        }
    </style>
</head>
<body>

    <div class="sidebar-overlay" id="sidebarOverlay" onclick="closeSidebar()"></div>
    <div class="sidebar-menu" id="sidebarMenu">
        <div class="sidebar-header">
            <h3><i class="fa-solid fa-bars"></i> Opções</h3>
            <i class="fa-solid fa-xmark close-sidebar-btn" onclick="closeSidebar()"></i>
        </div>
        <ul class="sidebar-links">
            <li onclick="closeSidebar()"><i class="fa-solid fa-house"></i> Início</li>
            <li onclick="closeSidebar()"><i class="fa-solid fa-trophy"></i> Categorias</li>
            <li id="menuUserBtn" onclick="openUserLoginModal()"><i class="fa-solid fa-right-to-bracket"></i> Entrar na Conta</li>
            <li onclick="openAdminPasswordModal()"><i class="fa-solid fa-user-gear"></i> Área do Administrador</li>
            <li id="logoutAdmBtn" style="display: none; color: #ff4d5e;" onclick="logo
