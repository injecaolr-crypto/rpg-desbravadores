<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RPG dos Desbravadores - Físico e Espiritual</title>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Inter:wght@400;600;700&display=swap" rel="stylesheet" media="print" onload="this.media='all'">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" media="print" onload="this.media='all'">
    <script src="https://unpkg.com/html5-qrcode" type="text/javascript" defer></script>

    <style>
        *, *::before, *::after {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            font-size: 14px;
            line-height: 1.45;
            max-width: 100vw;
            overflow-x: hidden;
        }

        .hidden { display: none !important; }

        .font-game {
            font-family: 'Cinzel', Georgia, "Times New Roman", serif;
            font-weight: 700;
            letter-spacing: 0.03em;
        }

        .fa-solid::before { font-style: normal; }
        .fa-crown::before { content: "👑 "; }
        .fa-pen-to-square::before { content: "✏️ "; }
        .fa-graduation-cap::before { content: "🎓 "; }
        .fa-person-hiking::before { content: "🥾 "; }
        .fa-book-bible::before { content: "📖 "; }
        .fa-id-card::before { content: "🪪 "; }
        .fa-file-lines::before { content: "📄 "; }
        .fa-key::before { content: "🔑 "; }
        .fa-shield-halved::before, .fa-shield::before { content: "🛡️ "; }
        .fa-download::before { content: "💾 "; }
        .fa-upload::before { content: "📂 "; }
        .fa-route::before { content: "🗺️ "; }
        .fa-xmark::before { content: "✕"; font-weight: 700; }
        .fa-address-card::before { content: "📋 "; }
        .fa-cloud-arrow-up::before { content: "☁️ "; }
        .fa-check::before { content: "✔ "; }
        .fa-file-signature::before { content: "✍️ "; }
        .fa-circle-info::before { content: "ℹ️ "; }
        .fa-file-invoice::before { content: "📑 "; }
        .fa-print::before { content: "🖨️ "; }
        .fa-user-shield::before { content: "🛡️ "; }
        .fa-qrcode::before { content: "📷 "; }
        .fa-camera::before { content: "📸 "; }
        .fa-file-pdf::before { content: "📕 "; }
        .fa-cake-candles::before { content: "🎂"; }
        .fa-hand-holding-heart::before, .fa-hands-holding-child::before { content: "🤝"; }
        .fa-pen-clip::before { content: "✍️"; }
        .fa-users::before, .fa-people-group::before, .fa-users-line::before, .fa-user-group::before { content: "👥"; }
        .fa-flag::before { content: "🚩"; }
        .fa-person-swimming::before { content: "🏊"; }
        .fa-apple-whole::before { content: "🍎"; }
        .fa-carrot::before { content: "🥕"; }
        .fa-paw::before, .fa-otter::before { content: "🐾"; }
        .fa-droplet::before { content: "💧"; }
        .fa-campground::before, .fa-tent::before, .fa-tents::before { content: "⛺"; }
        .fa-rope::before { content: "🪢"; }
        .fa-shoe-prints::before { content: "👣"; }
        .fa-palette::before { content: "🎨"; }
        .fa-bug::before { content: "🦋"; }
        .fa-fire::before, .fa-fire-burner::before { content: "🔥"; }
        .fa-seedling::before, .fa-leaf::before, .fa-tree::before { content: "🌿"; }
        .fa-award::before, .fa-medal::before, .fa-certificate::before { content: "🏅"; }
        .fa-book-open::before, .fa-book::before, .fa-book-bookmark::before, .fa-book-atlas::before { content: "📚"; }
        .fa-scroll::before, .fa-bible::before { content: "📜"; }
        .fa-feather::before, .fa-feather-pointed::before { content: "✒️"; }
        .fa-music::before { content: "🎵"; }
        .fa-user-plus::before { content: "➕"; }
        .fa-utensils::before { content: "🍽️"; }
        .fa-church::before, .fa-place-of-worship::before { content: "⛪"; }
        .fa-dumbbell::before, .fa-person-running::before, .fa-person-biking::before { content: "🏃"; }
        .fa-ban-smoking::before, .fa-ban::before { content: "🚫"; }
        .fa-hands-praying::before { content: "🙏"; }
        .fa-map-location-dot::before, .fa-location-crosshairs::before, .fa-compass::before { content: "🧭"; }
        .fa-shield-heart::before, .fa-heart::before, .fa-heart-pulse::before { content: "❤️"; }
        .fa-list-check::before { content: "☑️"; }
        .fa-backpack::before { content: "🎒"; }
        .fa-person-chalkboard::before, .fa-chalkboard-user::before, .fa-podium::before { content: "🗣️"; }
        .fa-eye::before { content: "👁️"; }
        .fa-house-chimney::before, .fa-house-user::before, .fa-people-roof::before { content: "🏠"; }
        .fa-hand-holding-hand::before, .fa-handshake-angle::before, .fa-hands-bound::before { content: "🤝"; }
        .fa-building-columns::before { content: "🏛️"; }
        .fa-star::before { content: "⭐"; }
        .fa-kit-medical::before, .fa-suitcase-medical::before { content: "🩺"; }
        .fa-calendar-days::before { content: "📅"; }
        .fa-hammer::before, .fa-axe::before { content: "🪓"; }
        .fa-signal::before { content: "📡"; }
        .fa-scale-balanced::before { content: "⚖️"; }
        .fa-globe::before, .fa-earth-americas::before, .fa-globe-americas::before { content: "🌎"; }
        .fa-champagne-glasses::before { content: "🎉"; }
        .fa-bone::before { content: "🦴"; }
        .fa-briefcase::before { content: "💼"; }
        .fa-cloud-rain::before { content: "🌧️"; }
        .fa-signs-post::before { content: "🪧"; }
        .fa-basketball::before { content: "🏀"; }
        .fa-bullseye::before { content: "🎯"; }
        .fa-mountain::before { content: "⛰️"; }
        .fa-comments::before { content: "💬"; }
        .fa-face-smile::before { content: "😊"; }
        .fa-people-arrows::before { content: "👥"; }
        .fa-wallet::before, .fa-hand-holding-dollar::before, .fa-file-invoice-dollar::before { content: "💰"; }
        .fa-sitemap::before { content: "🗂️"; }
        .fa-cross::before { content: "✝️"; }
        .fa-bullhorn::before { content: "📢"; }
        .fa-sun::before, .fa-cloud-sun::before { content: "☀️"; }
        .fa-archway::before { content: "⛩️"; }
        .fa-shield-dog::before { content: "🐍"; }
        .fa-person-military-pointing::before { content: "🫡"; }
        .fa-dove::before { content: "🕊️"; }
        .fa-user-tie::before { content: "👔"; }
        .fa-triangle-exclamation::before { content: "⚠️"; }

        input[type="file"] {
            color: #94a3b8;
            font-size: 11px;
        }

        input[type="file"]::file-selector-button {
            background-color: #d97706;
            color: #ffffff;
            border: 1px solid #f59e0b;
            border-radius: 8px;
            padding: 6px 10px;
            margin-right: 8px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
            transition: filter 0.2s ease;
        }

        input[type="file"]::file-selector-button:hover {
            filter: brightness(1.08);
        }

        input[type="file"]::-webkit-file-upload-button {
            background-color: #d97706;
            color: #ffffff;
            border: 1px solid #f59e0b;
            border-radius: 8px;
            padding: 6px 10px;
            margin-right: 8px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
        }

        .file-sig-input::file-selector-button {
            background-color: #ca8a04;
            color: #020617;
            border: 1px solid #facc15;
        }

        .file-sig-input::-webkit-file-upload-button {
            background-color: #ca8a04;
            color: #020617;
            border: 1px solid #facc15;
        }

        .file-rep-sig-input::file-selector-button {
            background-color: #d97706;
            color: #ffffff;
            border: 1px solid #b45309;
            padding: 4px 8px;
            font-size: 10px;
        }

        .file-rep-sig-input::-webkit-file-upload-button {
            background-color: #d97706;
            color: #ffffff;
            border: 1px solid #b45309;
            padding: 4px 8px;
            font-size: 10px;
        }

        .app-header {
            background-color: #d97706;
            border-bottom: 4px solid #92400e;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35);
            padding: 12px 16px;
            position: sticky;
            top: 0;
            z-index: 40;
        }

        .header-inner {
            max-width: 896px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        @media (min-width: 768px) {
            .header-inner {
                flex-direction: row;
                justify-content: space-between;
                align-items: center;
            }
        }

        .brand-box {
            display: flex;
            align-items: center;
            gap: 12px;
            min-width: 0;
        }

        .logo-avatar {
            width: 48px;
            height: 48px;
            min-width: 48px;
            max-width: 48px;
            min-height: 48px;
            max-height: 48px;
            background-color: #facc15;
            border-radius: 9999px;
            border: 2px solid #78350f;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #451a03;
            font-weight: 700;
            font-size: 18px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.25);
        }

        .logo-avatar img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .brand-text { min-width: 0; }
        .header-title {
            font-size: 19px;
            color: #fef9c3;
            line-height: 1.2;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        @media (min-width: 768px) {
            .header-title { font-size: 22px; }
        }

        .header-sub {
            font-size: 12px;
            color: #fde68a;
        }

        .header-author {
            font-size: 10px;
            color: #fef9c3;
            font-weight: 600;
            margin-top: 2px;
        }

        .hud-box {
            background-color: rgba(69, 26, 3, 0.68);
            border: 1px solid rgba(245, 158, 11, 0.42);
            border-radius: 12px;
            padding: 9px 14px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 14px;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.25);
        }

        .hud-player {
            cursor: pointer;
            min-width: 0;
        }

        .hud-label {
            font-size: 10px;
            color: #fcd34d;
            font-weight: 700;
            letter-spacing: 0.05em;
            display: block;
        }

        .hud-name {
            font-size: 13px;
            font-weight: 700;
            color: #ffffff;
            display: block;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            max-width: 165px;
        }

        .hud-age {
            font-size: 10px;
            color: #fde68a;
            display: block;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            max-width: 165px;
        }

        .hud-xp-wrap {
            border-left: 1px solid rgba(180, 83, 9, 0.65);
            padding-left: 12px;
            flex-shrink: 0;
        }

        .hud-xp-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            font-size: 11px;
            margin-bottom: 4px;
        }

        .hud-rank { color: #fde047; font-weight: 700; }
        .hud-xp-text { color: #fde68a; font-weight: 700; }

        .xp-track {
            width: 116px;
            height: 8px;
            background-color: #1e293b;
            border-radius: 9999px;
            overflow: hidden;
            border: 1px solid rgba(180, 83, 9, 0.5);
        }

        @media (min-width: 768px) {
            .xp-track { width: 128px; }
        }

        .xp-fill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, #eab308, #f59e0b);
            transition: width 0.4s ease;
        }

        .main-container {
            flex-grow: 1;
            max-width: 896px;
            width: 100%;
            margin: 0 auto;
            padding: 14px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        @media (min-width: 768px) {
            .main-container { padding: 24px; }
        }

        .card-box {
            width: 100%;
            background-color: #1e293b;
            border: 1px solid #334155;
            border-radius: 16px;
            padding: 14px;
            margin-bottom: 14px;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.25);
        }

        @media (min-width: 768px) {
            .card-box { padding: 16px; }
        }

        .card-class-selector {
            border: 2px solid rgba(217, 119, 6, 0.65);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        @media (min-width: 768px) {
            .card-class-selector { flex-direction: row; }
        }

        .selector-title {
            font-size: 13px;
            color: #fbbf24;
            text-transform: uppercase;
            margin-bottom: 2px;
            text-align: center;
        }

        .selector-sub {
            font-size: 12px;
            color: #cbd5e1;
            text-align: center;
        }

        @media (min-width: 768px) {
            .selector-title, .selector-sub { text-align: left; }
        }

        select, input[type="text"], input[type="tel"], input[type="password"], textarea {
            background-color: #0f172a;
            border: 1px solid #334155;
            color: #ffffff;
            border-radius: 12px;
            padding: 9px 12px;
            font-size: 12px;
            font-family: inherit;
            outline: none;
        }

        select:focus, input:focus, textarea:focus {
            border-color: #f59e0b;
        }

        .class-select {
            width: 100%;
            border: 2px solid #f59e0b;
            color: #fde047;
            font-weight: 700;
            padding: 10px 14px;
            cursor: pointer;
        }

        @media (min-width: 768px) {
            .class-select { width: auto; }
        }

        .tabs-row {
            width: 100%;
            display: flex;
            gap: 10px;
            margin-bottom: 14px;
        }

        .btn {
            border: none;
            border-radius: 12px;
            padding: 8px 12px;
            font-size: 12px;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            transition: all 0.2s ease;
            color: #ffffff;
            text-decoration: none;
        }

        .btn:hover { filter: brightness(1.06); }
        .btn:active { transform: scale(0.98); }

        .btn-tab {
            flex: 1;
            padding: 11px 8px;
            border-radius: 16px;
            box-shadow: 0 6px 14px rgba(0, 0, 0, 0.25);
        }

        .btn-amber { background-color: #d97706; border: 2px solid #f59e0b; }
        .btn-blue { background-color: #2563eb; border: 2px solid #3b82f6; }
        .btn-emerald { background-color: #047857; border: 1px solid #10b981; }
        .btn-slate { background-color: #1e293b; border: 2px solid #334155; color: #cbd5e1; }
        .btn-slate-solid { background-color: #334155; border: 1px solid #475569; color: #e2e8f0; }
        .btn-leader { background-color: #334155; border: 1px solid rgba(245, 158, 11, 0.35); color: #fcd34d; }
        .btn-yellow { background-color: #ca8a04; color: #020617; }
        .btn-red { background-color: #dc2626; color: #ffffff; }

        .tools-card {
            background-color: rgba(30, 41, 59, 0.85);
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
            align-items: center;
            margin-bottom: 12px;
        }

        @media (min-width: 768px) {
            .tools-card { justify-content: space-between; }
        }

        .tools-group {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
        }

        .backup-card {
            width: 100%;
            background-color: rgba(15, 23, 42, 0.9);
            border: 1px solid rgba(30, 58, 138, 0.75);
            border-radius: 14px;
            padding: 10px 14px;
            margin-bottom: 22px;
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: space-between;
            align-items: center;
        }

        .backup-text {
            font-size: 11px;
            color: #bfdbfe;
        }

        .map-card {
            width: 100%;
            background-color: rgba(15, 23, 42, 0.85);
            border: 2px solid #334155;
            border-radius: 24px;
            padding: 18px 14px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 18px 36px rgba(0, 0, 0, 0.4);
        }

        @media (min-width: 768px) {
            .map-card { padding: 24px; }
        }

        .map-badge-wrap {
            text-align: center;
            margin-bottom: 22px;
        }

        .map-badge {
            display: inline-block;
            background-color: rgba(245, 158, 11, 0.12);
            color: #fbbf24;
            border: 1px solid rgba(245, 158, 11, 0.35);
            padding: 6px 16px;
            border-radius: 9999px;
            font-size: 12px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }

        #questMap {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 24px;
            position: relative;
            padding: 16px 0;
        }

        .map-path-line {
            position: absolute;
            left: 50%;
            top: 20px;
            bottom: 20px;
            width: 6px;
            background: linear-gradient(to bottom, #d97706, #3b82f6, #10b981);
            transform: translateX(-50%);
            z-index: 0;
            border-radius: 9999px;
        }

        .quest-node-wrap {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 6px 0;
            align-self: center;
            z-index: 10;
            width: 100%;
            padding: 0 14px;
        }

        @media (min-width: 768px) {
            .quest-node-wrap { width: auto; padding: 0; }
            .node-left { align-self: flex-start; margin-left: 64px; }
            .node-right { align-self: flex-end; margin-right: 64px; }
            .node-center { align-self: center; }
        }

        .node-relative {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .you-are-here {
            position: absolute;
            top: -26px;
            background-color: #facc15;
            color: #020617;
            font-weight: 700;
            font-size: 10px;
            padding: 2px 8px;
            border-radius: 9999px;
            border: 1px solid #78350f;
            white-space: nowrap;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
            animation: bounceBadge 1.6s infinite;
        }

        @keyframes bounceBadge {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-4px); }
        }

        .map-node {
            width: 66px;
            height: 66px;
            border-radius: 16px;
            border: 4px solid #334155;
            background-color: #1e293b;
            color: #64748b;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            cursor: pointer;
            position: relative;
            box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35);
            transition: transform 0.25s ease;
        }

        @media (min-width: 768px) {
            .map-node { width: 78px; height: 78px; font-size: 24px; }
        }

        .map-node:hover { transform: scale(1.08); }

        .node-completed {
            background-color: #059669;
            border-color: #34d399;
            color: #ffffff;
            box-shadow: 0 8px 18px rgba(6, 78, 59, 0.55);
        }

        .node-unlocked-fisico {
            background-color: #d97706;
            border-color: #fbbf24;
            color: #ffffff;
            box-shadow: 0 10px 20px rgba(120, 53, 15, 0.6);
        }

        .node-unlocked-espiritual {
            background-color: #2563eb;
            border-color: #60a5fa;
            color: #ffffff;
            box-shadow: 0 10px 20px rgba(30, 58, 138, 0.6);
        }

        .node-id-badge {
            position: absolute;
            bottom: -8px;
            right: -8px;
            background-color: #020617;
            color: #fbbf24;
            border: 1px solid #d97706;
            font-size: 10px;
            padding: 2px 6px;
            border-radius: 9999px;
            font-weight: 700;
        }

        .node-label-card {
            margin-top: 8px;
            text-align: center;
            background-color: rgba(2, 6, 23, 0.92);
            padding: 6px 12px;
            border-radius: 12px;
            border: 1px solid #1e293b;
            max-width: 235px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
        }

        .node-cat { font-size: 9px; font-weight: 700; color: #fbbf24; display: block; }
        .node-title { font-size: 11px; font-weight: 600; color: #ffffff; display: block; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .node-status { font-size: 9px; font-weight: 700; display: block; margin-top: 2px; }
        .status-done { color: #34d399; }
        .status-open { color: #fcd34d; }
        .status-lock { color: #64748b; }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 50;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 12px;
            overflow-y: auto;
        }

        .modal-box {
            background-color: #1e293b;
            border: 2px solid #d97706;
            border-radius: 16px;
            width: 100%;
            max-width: 460px;
            padding: 18px;
            position: relative;
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 20px 45px rgba(0, 0, 0, 0.65);
        }

        @media (min-width: 768px) {
            .modal-box { padding: 22px; }
        }

        .profile-top-bar {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 10px;
            margin-bottom: 12px;
            padding-right: 26px;
        }

        .profile-photo-tab {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            background-color: #0f172a;
            border: 1.5px solid #f59e0b;
            border-radius: 12px;
            padding: 5px;
            width: 76px;
            flex-shrink: 0;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.35);
        }

        .profile-photo-frame {
            width: 64px;
            height: 72px;
            border-radius: 8px;
            background-color: #020617;
            border: 1px dashed #64748b;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #94a3b8;
            font-size: 9px;
            text-align: center;
        }

        .profile-photo-frame img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .profile-photo-btn-label {
            font-size: 9px;
            font-weight: 700;
            color: #fde047;
            background-color: #d97706;
            border-radius: 6px;
            padding: 2px 5px;
            width: 100%;
            text-align: center;
            white-space: nowrap;
        }

        .modal-box-lg {
            max-width: 680px;
            background-color: #0f172a;
            border-color: #059669;
            max-height: 95vh;
            display: flex;
            flex-direction: column;
        }

        .modal-close {
            position: absolute;
            top: 12px;
            right: 12px;
            background: transparent;
            border: none;
            color: #94a3b8;
            font-size: 18px;
            cursor: pointer;
            padding: 4px 8px;
        }

        .modal-close:hover { color: #ffffff; }

        .form-grid-2 {
            display: grid;
            grid-template-columns: 1fr;
            gap: 10px;
        }

        @media (min-width: 768px) {
            .form-grid-2 { grid-template-columns: 1fr 1fr; }
        }

        .form-group { margin-bottom: 10px; }
        .form-label {
            display: block;
            font-size: 11px;
            font-weight: 600;
            color: #cbd5e1;
            margin-bottom: 4px;
        }

        .box-inset {
            background-color: rgba(15, 23, 42, 0.85);
            border: 1px solid #334155;
            border-radius: 12px;
            padding: 11px;
            margin-bottom: 12px;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 8px;
            margin-top: 8px;
        }

        @media (min-width: 640px) {
            .gallery-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
        }

        .gallery-card {
            background-color: #020617;
            border: 1px solid #334155;
            border-radius: 8px;
            padding: 6px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: space-between;
            gap: 4px;
            min-width: 0;
        }

        .gallery-card img {
            width: 100%;
            height: 64px;
            object-fit: cover;
            border-radius: 6px;
            border: 1px solid #1e293b;
            display: block;
        }

        .modal-actions {
            display: flex;
            gap: 10px;
            margin-top: 12px;
        }

        .modal-actions .btn { flex: 1; padding: 10px; font-size: 12px; }

        .report-scroll {
            overflow-y: auto;
            flex-grow: 1;
            padding-right: 2px;
        }

        #printableReport {
            background-color: #ffffff;
            color: #0f172a;
            padding: 16px;
            border-radius: 12px;
            border: 1px solid #cbd5e1;
            font-size: 12px;
            width: 100%;
            max-width: 100%;
            overflow-wrap: anywhere;
            word-break: break-word;
        }

        @media (min-width: 768px) {
            #printableReport { padding: 22px; }
        }

        .rep-header {
            text-align: center;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 10px;
            margin-bottom: 12px;
        }

        .rep-badge {
            display: inline-block;
            font-size: 10px;
            font-weight: 700;
            color: #92400e;
            border: 1px solid #92400e;
            padding: 2px 8px;
            border-radius: 6px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }

        .rep-info-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 12px;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 10px;
            margin-bottom: 12px;
        }

        .rep-info-grid {
            flex: 1;
            min-width: 0;
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 6px;
        }

        .rep-photo-box {
            width: 76px;
            height: 88px;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            overflow: hidden;
            background-color: #f8fafc;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 9px;
            color: #64748b;
            flex-shrink: 0;
        }

        .rep-photo-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        .rep-quests-box {
            border: 1px solid #e2e8f0;
            border-radius: 8px;
            padding: 8px;
            background-color: #f8fafc;
            max-height: 290px;
            overflow-y: auto;
        }

        .rep-quest-item {
            font-size: 11.5px;
            display: flex;
            flex-direction: column;
            gap: 4px;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 8px;
            margin-bottom: 8px;
            break-inside: avoid;
            page-break-inside: avoid;
        }

        .rep-leader-sig-box {
            margin-top: 4px;
            border-top: 1px dashed #cbd5e1;
            padding: 4px 6px;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
            background-color: #fefce8;
            border-radius: 4px;
            break-inside: avoid;
            page-break-inside: avoid;
        }

        .rep-signatures-grid {
            margin-top: 20px;
            padding-top: 14px;
            border-top: 1px solid #e2e8f0;
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 18px;
            text-align: center;
            font-size: 10px;
            break-inside: avoid;
            page-break-inside: avoid;
        }

        .sig-slot {
            border-top: 1px solid #94a3b8;
            padding-top: 8px;
            min-width: 0;
            break-inside: avoid;
            page-break-inside: avoid;
        }

        .sig-slot img {
            max-height: 44px;
            max-width: 100%;
            margin: 0 auto 4px auto;
            display: block;
            object-fit: contain;
        }

        .app-footer {
            background-color: #0f172a;
            border-top: 1px solid #1e293b;
            text-align: center;
            padding: 14px;
            font-size: 11px;
            color: #64748b;
        }

        @page {
            size: A4 portrait;
            margin: 10mm;
        }

        @media print {
            html, body {
                background: #ffffff !important;
                color: #000000 !important;
                width: 100% !important;
                max-width: 100% !important;
                height: auto !important;
                min-height: 0 !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: visible !important;
            }

            .app-header,
            .main-container,
            .app-footer,
            .modal-close,
            .modal-actions,
            .no-print {
                display: none !important;
            }

            #reportModal {
                display: block !important;
                position: static !important;
                width: 100% !important;
                max-width: 100% !important;
                height: auto !important;
                min-height: 0 !important;
                margin: 0 !important;
                padding: 0 !important;
                background: #ffffff !important;
                overflow: visible !important;
            }

            #reportModal .modal-box-lg {
                display: block !important;
                position: static !important;
                width: 100% !important;
                max-width: 100% !important;
                height: auto !important;
                max-height: none !important;
                margin: 0 !important;
                padding: 0 !important;
                border: none !important;
                box-shadow: none !important;
                background: #ffffff !important;
                overflow: visible !important;
            }

            .report-scroll {
                display: block !important;
                position: static !important;
                width: 100% !important;
                height: auto !important;
                max-height: none !important;
                margin: 0 !important;
                padding: 0 !important;
                overflow: visible !important;
            }

            #printableReport {
                display: block !important;
                position: static !important;
                width: 100% !important;
                max-width: 100% !important;
                height: auto !important;
                margin: 0 !important;
                padding: 4px !important;
                border: none !important;
                border-radius: 0 !important;
                box-shadow: none !important;
                background: #ffffff !important;
                overflow: visible !important;
                font-size: 11px !important;
            }

            .rep-info-top {
                gap: 8px !important;
                break-inside: avoid;
                page-break-inside: avoid;
            }

            .rep-info-grid {
                grid-template-columns: repeat(2, minmax(0, 1fr)) !important;
                gap: 4px 8px !important;
            }

            #repQuestsContainer {
                display: block !important;
                max-height: none !important;
                height: auto !important;
                overflow: visible !important;
                border: none !important;
                padding: 2px 0 !important;
                background: #ffffff !important;
            }

            .rep-quest-item,
            .rep-leader-sig-box,
            .rep-signatures-grid,
            .sig-slot {
                break-inside: avoid !important;
                page-break-inside: avoid;
            }

            img {
                max-width: 100% !important;
                max-height: 92px !important;
                width: auto !important;
                height: auto !important;
                break-inside: avoid !important;
                page-break-inside: avoid;
            }

            .sig-slot img {
                max-height: 42px !important;
            }

            .rep-leader-sig-box img {
                max-height: 34px !important;
            }
        }
    </style>
</head>
<body>

<header class="app-header no-print">
    <div class="header-inner">
        <div class="brand-box">
            <div class="logo-avatar">
                <img src="LOGO.png" alt="Logotipo" onerror="this.style.display='none'; this.parentElement.innerHTML='🛡️';">
            </div>
            <div class="brand-text">
                <h1 id="headerClassName" class="font-game header-title">CLASSES DE AMIGO À GUIA</h1>
                <p class="header-sub">Trilha Dividida: Físico &amp; Espiritual</p>
                <p class="header-author"><i class="fa-solid fa-crown"></i> Projeto Líder Luiz Eduardo - Versão 2.2</p>
            </div>
        </div>

        <div class="hud-box">
            <div class="hud-player" onclick="openProfileModal()">
                <span class="hud-label">DESBRAVADOR(A) <i class="fa-solid fa-pen-to-square"></i></span>
                <span id="headerPlayerName" class="hud-name">Carregando...</span>
                <span id="headerPlayerAge" class="hud-age">10 anos</span>
            </div>
            <div class="hud-xp-wrap">
                <div class="hud-xp-top">
                    <span id="playerRank" class="font-game hud-rank">Patente: Aspirante</span>
                    <span class="hud-xp-text"><span id="playerXp">0</span> / <span id="nextLevelXp">500</span> XP</span>
                </div>
                <div class="xp-track">
                    <div id="xpBar" class="xp-fill"></div>
                </div>
            </div>
        </div>
    </div>
</header>

<main class="main-container">

    <div class="card-box card-class-selector no-print">
        <div>
            <h2 class="font-game selector-title"><i class="fa-solid fa-graduation-cap"></i> Selecione a Classe</h2>
            <p class="selector-sub">Escolha o cartão de classe:</p>
        </div>
        <select id="classSelector" onchange="changeActiveClasse(this.value)" class="class-select">
            <option value="amigo">Classe de Amigo &amp; Avançada (10 anos)</option>
            <option value="companheiro">Classe de Companheiro &amp; Avançada (11 anos)</option>
            <option value="pesquisador">Classe de Pesquisador &amp; Avançada (12 anos)</option>
            <option value="pioneiro">Classe de Pioneiro &amp; Avançada (13 anos)</option>
            <option value="excursionista">Classe de Excursionista &amp; Avançada (14 anos)</option>
            <option value="guia">Classe de Guia &amp; Avançada (15 anos)</option>
        </select>
    </div>

    <div class="tabs-row no-print">
        <button id="btnTabFisico" onclick="switchTab('fisico')" class="btn btn-tab btn-amber">
            <i class="fa-solid fa-person-hiking"></i> Trilha Física e Prática
        </button>
        <button id="btnTabEspiritual" onclick="switchTab('espiritual')" class="btn btn-tab btn-slate">
            <i class="fa-solid fa-book-bible"></i> Trilha Espiritual e de Leitura
        </button>
    </div>

    <div class="card-box tools-card no-print">
        <span style="font-size: 12px; color: #cbd5e1;">Ferramentas:</span>
        <div class="tools-group">
            <button onclick="openProfileModal()" class="btn btn-amber">
                <i class="fa-solid fa-id-card"></i> Ficha &amp; Identidade
            </button>
            <button onclick="openReportModal()" class="btn btn-emerald">
                <i class="fa-solid fa-file-lines"></i> Relatório Geral
            </button>
            <button onclick="openAdvisorModal()" class="btn btn-leader">
                <i class="fa-solid fa-key"></i> Líder
            </button>
        </div>
    </div>

    <div class="backup-card no-print">
        <span class="backup-text"><i class="fa-solid fa-shield-halved"></i> Backup local para não perder dados ao limpar o navegador:</span>
        <div class="tools-group">
            <button onclick="exportBackupFile()" class="btn btn-blue" style="padding: 6px 10px; font-size: 11px;">
                <i class="fa-solid fa-download"></i> Salvar Backup
            </button>
            <button onclick="document.getElementById('importBackupInput').click()" class="btn btn-slate-solid" style="padding: 6px 10px; font-size: 11px;">
                <i class="fa-solid fa-upload"></i> Restaurar
            </button>
            <input type="file" id="importBackupInput" accept=".json,application/json" onchange="importBackupFile(event)" class="hidden">
        </div>
    </div>

    <div class="map-card">
        <div class="map-badge-wrap no-print">
            <span id="mapTitleBadge" class="map-badge"><i class="fa-solid fa-route"></i> Trilha Física e Prática</span>
        </div>

        <div id="questMap">
            <div class="map-path-line no-print"></div>
        </div>
    </div>

</main>

<div id="profileModal" class="modal-backdrop hidden">
    <div class="modal-box">
        <button onclick="closeProfileModal()" class="modal-close"><i class="fa-solid fa-xmark"></i></button>

        <div class="profile-top-bar">
            <div>
                <h3 class="font-game" style="font-size: 17px; color: #fbbf24; margin-bottom: 3px;"><i class="fa-solid fa-address-card"></i> Ficha Cadastral do Desbravador</h3>
                <p style="font-size: 12px; color: #cbd5e1;">Preencha seus dados oficiais.</p>
            </div>

            <div class="profile-photo-tab" onclick="document.getElementById('inputProfilePhoto').click()" title="Bater foto para a ficha">
                <div id="profilePhotoFrame" class="profile-photo-frame">
                    <span id="profilePhotoPlaceholder"><i class="fa-solid fa-camera" style="font-size: 15px; display: block; margin-bottom: 2px;"></i>Foto 3x4</span>
                    <img id="imgProfilePhotoPreview" src="" alt="Foto do Desbravador" class="hidden">
                </div>
                <span class="profile-photo-btn-label"><i class="fa-solid fa-camera"></i> Bater Foto</span>
            </div>
            <input type="file" id="inputProfilePhoto" accept="image/*" capture="environment" onchange="handleProfilePhotoCapture(event)" class="hidden">
        </div>

        <div id="removeProfilePhotoRow" class="hidden" style="text-align: right; margin-top: -6px; margin-bottom: 8px;">
            <button type="button" onclick="removeProfilePhoto()" style="background: none; border: none; color: #f87171; font-size: 10px; text-decoration: underline; cursor: pointer;">Remover foto da ficha</button>
        </div>

        <form id="profileForm" onsubmit="saveProfile(event)">
            <div class="form-group">
                <label class="form-label">Nome Completo *</label>
                <input type="text" id="inputName" required style="width: 100%;">
            </div>
            <div class="form-grid-2">
                <div class="form-group">
                    <label class="form-label">Data de Nascimento (DD/MM/AAAA) *</label>
                    <input type="text" id="inputDob" placeholder="Ex: 15/10/2014" required oninput="calculateAgeFromText(this.value)" style="width: 100%;">
                </div>
                <div class="form-group">
                    <label class="form-label">Idade Calculada</label>
                    <input type="text" id="inputAge" readonly style="width: 100%; background-color: #020617; color: #fbbf24; font-weight: 700;">
                </div>
            </div>
            <div class="form-grid-2">
                <div class="form-group">
                    <label class="form-label">Número de Celular</label>
                    <input type="tel" id="inputPhone" placeholder="Ex: (92) 99999-9999" style="width: 100%;">
                </div>
                <div class="form-group">
                    <label class="form-label">CPF</label>
                    <input type="text" id="inputCpf" style="width: 100%;">
                </div>
            </div>
            <div class="form-grid-2">
                <div class="form-group">
                    <label class="form-label">Nome do Pai</label>
                    <input type="text" id="inputFather" style="width: 100%;">
                </div>
                <div class="form-group">
                    <label class="form-label">Nome da Mãe</label>
                    <input type="text" id="inputMother" style="width: 100%;">
                </div>
            </div>
            <div class="form-group">
                <label class="form-label">Tipo Sanguíneo</label>
                <select id="inputBlood" style="width: 100%;">
                    <option value="Não informado">Selecione...</option>
                    <option value="A+">A+</option><option value="A-">A-</option>
                    <option value="B+">B+</option><option value="B-">B-</option>
                    <option value="AB+">AB+</option><option value="AB-">AB-</option>
                    <option value="O+">O+</option><option value="O-">O-</option>
                </select>
            </div>
            <div class="form-group">
                <label class="form-label">Alergias ou Cuidados Médicos</label>
                <input type="text" id="inputAllergies" style="width: 100%;">
            </div>
            <div class="form-group">
                <label class="form-label">Endereço Residencial</label>
                <input type="text" id="inputAddress" style="width: 100%;">
            </div>
            <div class="modal-actions">
                <button type="button" onclick="closeProfileModal()" class="btn btn-slate-solid">Fechar</button>
                <button type="submit" class="btn btn-amber">Salvar Ficha</button>
            </div>
        </form>
    </div>
</div>

<div id="questModal" class="modal-backdrop hidden">
    <div class="modal-box">
        <button onclick="closeModal()" class="modal-close"><i class="fa-solid fa-xmark"></i></button>
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; padding-right: 26px;">
            <div id="modalCategory" style="font-size: 11px; font-weight: 700; color: #fbbf24; text-transform: uppercase;">Categoria</div>
            <div id="modalXpBadge" style="font-size: 11px; background-color: #451a03; color: #fde047; padding: 2px 8px; border-radius: 6px; font-weight: 700; border: 1px solid rgba(217, 119, 6, 0.5);">+50 XP</div>
        </div>
        <h3 id="modalTitle" class="font-game" style="font-size: 18px; color: #ffffff; margin-bottom: 8px;">Título da Missão</h3>
        <p id="modalDescription" class="box-inset" style="font-size: 12px; color: #cbd5e1; line-height: 1.5;">Descrição...</p>

        <div class="form-group">
            <label class="form-label" style="color: #fcd34d;"><i class="fa-solid fa-pen-to-square"></i> Suas Anotações / Resposta / Resumo:</label>
            <textarea id="modalUserNote" rows="3" placeholder="Digite aqui o que foi pedido neste requisito..." style="width: 100%;"></textarea>
        </div>

        <div class="box-inset">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px;">
                <label class="form-label" style="color: #fbbf24; margin: 0;"><i class="fa-solid fa-cloud-arrow-up"></i> Anexar Comprovantes (Fotos ou PDF):</label>
                <span id="attachmentsCountBadge" style="font-size: 10px; color: #94a3b8; font-weight: 700;">0 anexos</span>
            </div>
            <p style="font-size: 10px; color: #94a3b8; margin-bottom: 8px;">Selecione várias fotos de uma vez ou adicione mais fotos em seguida.</p>
            <input type="file" id="modalFileUpload" accept="image/*,.pdf" multiple onchange="handleFileUpload(event)" style="width: 100%;">

            <div id="filePreviewContainer" class="hidden" style="margin-top: 10px;">
                <div id="filePreviewInfo" style="font-size: 11px; color: #34d399; font-weight: 700;"><i class="fa-solid fa-check"></i> Anexados com sucesso!</div>
                <div id="attachmentsGallery" class="gallery-grid"></div>
                <button type="button" onclick="removeAllFiles()" style="background: none; border: none; color: #f87171; font-size: 10px; text-decoration: underline; cursor: pointer; display: block; margin: 8px auto 0 auto;">Remover todos os anexos</button>
            </div>
        </div>

        <div class="box-inset" style="border-color: rgba(234, 179, 8, 0.5);">
            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px;">
                <label class="form-label" style="color: #facc15; margin: 0;"><i class="fa-solid fa-file-signature"></i> Assinatura Digital do Líder (Foto ou Arquivo):</label>
                <span id="signatureStatusBadge" style="font-size: 10px; color: #f87171; font-weight: 700;">Pendente</span>
            </div>
            <p style="font-size: 10px; color: #94a3b8; margin-bottom: 8px;">Exige a senha do líder (lider123) para selecionar imagem/arquivo ou fotografar e converter para PNG limpo.</p>

            <input type="file" id="modalSignatureUpload" accept="image/*" onchange="handleSignatureCameraCapture(event)" class="file-sig-input" style="width: 100%;">

            <div id="signaturePreviewContainer" class="hidden" style="margin-top: 8px; text-align: center; background-color: #020617; padding: 8px; border-radius: 8px; border: 1px solid rgba(234, 179, 8, 0.3);">
                <img id="imgSignaturePreview" src="" alt="Assinatura" style="max-height: 52px; margin: 0 auto; background-color: #ffffff; padding: 3px; border-radius: 4px; display: block;">
                <button type="button" onclick="removeSignature()" style="background: none; border: none; color: #f87171; font-size: 10px; text-decoration: underline; cursor: pointer; display: block; margin: 6px auto 0 auto;">Remover Assinatura</button>
            </div>
        </div>

        <div id="modalStatusBox" class="box-inset" style="font-size: 11px; color: #94a3b8; display: flex; align-items: center; gap: 6px;">
            <i class="fa-solid fa-circle-info"></i>
            <span id="modalStatusText">Status: Pendente.</span>
        </div>

        <div class="modal-actions">
            <button onclick="closeModal()" class="btn btn-slate-solid">Fechar</button>
            <button id="modalActionBtn" onclick="requestValidation()" class="btn btn-amber">Salvar e Concluir</button>
        </div>
    </div>
</div>

<div id="reportModal" class="modal-backdrop hidden">
    <div class="modal-box modal-box-lg">
        <div class="no-print" style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
            <h3 class="font-game" style="color: #34d399; font-size: 17px;"><i class="fa-solid fa-file-invoice"></i> Relatórios da Classe</h3>
            <button onclick="closeReportModal()" style="background: none; border: none; color: #94a3b8; font-size: 18px; cursor: pointer; padding: 4px 8px;"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <div class="tabs-row no-print" style="margin-bottom: 10px;">
            <button onclick="switchReportTab('fisico')" id="repTabBtnFisico" class="btn btn-tab btn-amber"><i class="fa-solid fa-person-hiking"></i> Físico</button>
            <button onclick="switchReportTab('espiritual')" id="repTabBtnEspiritual" class="btn btn-tab btn-slate"><i class="fa-solid fa-book-bible"></i> Espiritual</button>
        </div>

        <div class="report-scroll">
            <div id="printableReport">
                <div class="rep-header">
                    <span class="rep-badge">Classe de Amigo</span>
                    <h2 id="repMainTitle" class="font-game" style="font-size: 16px; margin-top: 6px;">CLUBE DE DESBRAVADORES - RELATÓRIO FÍSICO E PRÁTICO</h2>
                    <p style="color: #475569; font-size: 11px;">Portfólio Oficial do Desbravador</p>
                    <p style="font-size: 10px; color: #64748b; margin-top: 2px;">Projeto Líder Luiz Eduardo - Versão 2.2</p>
                </div>

                <div class="rep-info-top">
                    <div class="rep-info-grid">
                        <div><strong>Nome:</strong> <span id="repName">-</span></div>
                        <div><strong>Idade:</strong> <span id="repAge">-</span></div>
                        <div><strong>Celular:</strong> <span id="repPhone">-</span></div>
                        <div><strong>CPF:</strong> <span id="repCpf">-</span></div>
                        <div><strong>Pai:</strong> <span id="repFather">-</span></div>
                        <div><strong>Mãe:</strong> <span id="repMother">-</span></div>
                        <div><strong>Tipo Sanguíneo:</strong> <span id="repBlood">-</span></div>
                        <div><strong>Alergias:</strong> <span id="repAllergies">-</span></div>
                    </div>
                    <div id="repPhotoBox" class="rep-photo-box">
                        <span id="repPhotoPlaceholder">Sem foto</span>
                        <img id="imgRepPhoto" src="" alt="Foto" class="hidden">
                    </div>
                </div>

                <div>
                    <h4 id="repSectionTitle" style="font-weight: 700; font-size: 13px; color: #92400e; margin-bottom: 6px;">Progresso Físico e Prático:</h4>
                    <div id="repQuestsContainer" class="rep-quests-box"></div>
                </div>

                <div class="rep-signatures-grid">
                    <div class="sig-slot">
                        <div id="sigDiretorPreview"></div>
                        <strong>Diretor(a)</strong>
                        <div class="no-print" style="margin-top: 6px;">
                            <input type="file" accept="image/*" onchange="handleReportSignature(event, 'diretor')" class="file-rep-sig-input" style="width: 100%;">
                        </div>
                    </div>
                    <div class="sig-slot">
                        <div id="sigRegionalPreview"></div>
                        <strong>Regional</strong>
                        <div class="no-print" style="margin-top: 6px;">
                            <input type="file" accept="image/*" onchange="handleReportSignature(event, 'regional')" class="file-rep-sig-input" style="width: 100%;">
                        </div>
                    </div>
                    <div class="sig-slot">
                        <div id="sigDistritalPreview"></div>
                        <strong>Distrital</strong>
                        <div class="no-print" style="margin-top: 6px;">
                            <input type="file" accept="image/*" onchange="handleReportSignature(event, 'distrital')" class="file-rep-sig-input" style="width: 100%;">
                        </div>
                    </div>
                    <div class="sig-slot">
                        <div id="sigInstrutorPreview"></div>
                        <strong>Instrutor de classes</strong>
                        <div class="no-print" style="margin-top: 6px;">
                            <input type="file" accept="image/*" onchange="handleReportSignature(event, 'instrutor')" class="file-rep-sig-input" style="width: 100%;">
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="modal-actions no-print" style="border-top: 1px solid #1e293b; padding-top: 10px;">
            <button onclick="closeReportModal()" class="btn btn-slate-solid">Fechar</button>
            <button onclick="if(window.AndroidPrint) { AndroidPrint.printPage(); } else { window.print(); }" class="btn btn-emerald"><i class="fa-solid fa-print"></i> Imprimir</button>
        </div>
    </div>
</div>

<div id="advisorModal" class="modal-backdrop hidden">
    <div class="modal-box" style="max-width: 360px; border-color: #eab308;">
        <button onclick="closeAdvisorModal()" class="modal-close"><i class="fa-solid fa-xmark"></i></button>
        <h3 class="font-game" style="color: #facc15; font-size: 16px; margin-bottom: 6px;"><i class="fa-solid fa-user-shield"></i> Acesso do Conselheiro</h3>
        <p style="font-size: 12px; color: #cbd5e1; margin-bottom: 12px;">Insira a senha para aprovar fases do mapa instantaneamente.</p>
        <input type="password" id="advisorPasswordInput" placeholder="Senha do Conselheiro" style="width: 100%; margin-bottom: 12px;">
        <div class="modal-actions">
            <button onclick="closeAdvisorModal()" class="btn btn-slate-solid">Cancelar</button>
            <button onclick="verifyAdvisorLogin()" class="btn btn-yellow">Entrar Líder</button>
        </div>
    </div>
</div>

<div id="activationModal" class="modal-backdrop hidden" style="background-color: #020617;">
    <div class="modal-box" style="max-width: 400px; text-align: center; border-color: #f59e0b; background-color: #0f172a; border-radius: 22px;">
        <div style="width: 56px; height: 56px; background-color: rgba(245, 158, 11, 0.12); color: #fbbf24; border-radius: 9999px; display: flex; align-items: center; justify-content: center; margin: 0 auto 12px auto; border: 1px solid rgba(245, 158, 11, 0.35); font-size: 22px;">
            <i class="fa-solid fa-qrcode"></i>
        </div>
        <h3 class="font-game" style="color: #facc15; font-size: 18px; margin-bottom: 8px;">Ativação por QR Code</h3>
        <p style="font-size: 12px; color: #cbd5e1; margin-bottom: 16px; line-height: 1.5;">
            Aponte a câmera para o QR Code de liberação fornecido pela Liderança do Clube para ativar o aplicativo.
        </p>

        <div id="activationFormArea">
            <button onclick="startQrScanner()" class="btn btn-blue" style="width: 100%; padding: 12px; font-size: 13px;">
                <i class="fa-solid fa-camera"></i> Abrir Câmera para Ler QR Code
            </button>
        </div>

        <div id="qr-reader-container" class="hidden" style="margin-top: 12px;">
            <div id="reader" style="width: 100%; border-radius: 12px; overflow: hidden; background-color: #000000;"></div>
            <button onclick="stopQrScanner()" class="btn btn-red" style="width: 100%; margin-top: 10px;">
                Cancelar Leitura
            </button>
        </div>

        <div style="margin-top: 18px; padding-top: 12px; border-top: 1px solid #1e293b; font-size: 10px; color: #64748b;">
            Clube de Desbravadores • Área de Segurança
        </div>
    </div>
</div>

<footer class="app-footer no-print">
    Painel RPG dos Desbravadores • Projeto Líder Luiz Eduardo - Versão 2.2
</footer>

<script>
    const classesData = {
        amigo: {
            name: "Classe de Amigo & Avançada (10 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 10 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 10, cat: "III. Servindo", title: "1. Ação Comunitária", desc: "Dedicar duas horas ajudando alguém (visita, alimento ou projeto ecológico).", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-heart" },
                { id: 11, cat: "III. Servindo", title: "2. Redação de Cidadania", desc: "Escrever redação sobre como ser bom cidadão no lar e na escola.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-pen-clip" },
                { id: 12, cat: "IV. Amizade", title: "1. Qualidades e Regra Áurea", desc: "Mencionar dez qualidades de um bom amigo e praticar a Regra Áurea (Mt 7:12).", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-users" },
                { id: 13, cat: "IV. Amizade", title: "2. Hino Nacional", desc: "Saber cantar o Hino Nacional, história e autores da letra/música.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-flag" },
                { id: 14, cat: "V. Saúde", title: "1. Especialidade de Saúde", desc: "Completar Natação I, Cultura física, Nós e amarras ou Segurança na água.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-swimming" },
                { id: 15, cat: "V. Saúde", title: "2. Experiência de Daniel", desc: "Explicar temperança, memorizar Dn 1:8 e escrever compromisso pessoal.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-apple-whole" },
                { id: 16, cat: "V. Saúde", title: "3. Dieta Saudável", desc: "Aprender princípios de dieta saudável e ajudar a preparar quadro de alimentos.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-carrot" },
                { id: 17, cat: "VI. Liderança", title: "1. Caminhada de 5 km", desc: "Acompanhar planejamento até a execução de uma caminhada de 5 km.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-hiking" },
                { id: 18, cat: "VII. Natureza", title: "1. Especialidade de Natureza", desc: "Completar Felinos, Cães, Mamíferos, Sementes ou Aves de estimação.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-paw" },
                { id: 19, cat: "VII. Natureza", title: "2. Purificação de Água", desc: "Aprender a purificar água e escrever sobre Jesus como a água da vida.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-droplet" },
                { id: 20, cat: "VII. Natureza", title: "3. Montar Barraca", desc: "Aprender e montar uma barraca em local apropriado.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-campground" },
                { id: 21, cat: "VIII. Acampamento", title: "1. Cordas e Nós", desc: "Cuidar de corda e fazer nós exigidos.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-rope" },
                { id: 22, cat: "VIII. Acampamento", title: "2. Especialidade Acampamento I", desc: "Completar a especialidade de Acampamento I.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-tent" },
                { id: 23, cat: "VIII. Acampamento", title: "3. Regras de Caminhada e Pista", desc: "Apresentar 10 regras de caminhada, o que fazer se perdido e seguir pista de 10 sinais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shoe-prints" },
                { id: 24, cat: "IX. Estilo de Vida", title: "1. Artes Manuais", desc: "Completar uma especialidade na área de Artes e habilidades manuais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-palette" },
                { id: 30, cat: "X. Avançada", title: "6. Flores e Insetos", desc: "Conhecer e identificar 10 flores silvestres e 10 insetos de sua região.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bug" },
                { id: 31, cat: "X. Avançada", title: "7. Fogueira Natural", desc: "Começar uma fogueira usando materiais naturais e mantê-la acesa.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire" },
                { id: 32, cat: "X. Avançada", title: "8. Uso Seguro de Lâminas", desc: "Usar faca, facão ou machadinha e conhecer 10 regras de segurança.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield-halved" },
                { id: 33, cat: "X. Avançada", title: "9. Especialidade Missionária/Agrícola", desc: "Escolher e completar especialidade em Atividades missionárias ou agrícolas.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-seedling" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Voto e Lei", desc: "Memorizar e explicar o Voto e a Lei do Desbravador.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-award" },
                { id: 4, cat: "I. Gerais", title: "4. Livro de Leitura", desc: "Ler o livro do Curso de Leitura do ano.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro Vaso de Barro", desc: "Ler o livro Vaso de Barro.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "I. Gerais", title: "6. Classe Bíblica", desc: "Participar ativamente da Classe Bíblica do seu Clube.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bible" },
                { id: 7, cat: "II. Espiritual", title: "1. Criação, Pragas, Tribos e Livros", desc: "a) Criação; b) 10 Pragas; c) 12 Tribos; d) 39 livros do AT.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scroll" },
                { id: 8, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Ler e explicar: João 3:16, Efésios 6:1-3, II Timóteo 3:16, Salmo 1.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 9, cat: "II. Espiritual", title: "3. Leitura Bíblica", desc: "Cumprir a leitura bíblica designada (Gn e Êx).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 25, cat: "X. Avançada", title: "1. Hino dos Desbravadores", desc: "Memorizar, cantar ou tocar o Hino dos Desbravadores e conhecer sua história.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-music" },
                { id: 26, cat: "X. Avançada", title: "2. Personagem do AT", desc: "Conversar sobre o amor, cuidado e livramento em José, Jonas, Ester ou Rute.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bookmark" },
                { id: 27, cat: "X. Avançada", title: "3. Trazer Amigos", desc: "Levar pelo menos dois amigos não adventistas à Escola Sabatina ou Clube.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-plus" },
                { id: 28, cat: "X. Avançada", title: "4. Boas Maneiras e Higiene", desc: "Conhecer princípios de higiene e boas maneiras à mesa.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-utensils" },
                { id: 29, cat: "X. Avançada", title: "5. Especialidade Arte de Acampar", desc: "Completar a especialidade de Arte de acampar.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire-burner" }
            ]
        },
        companheiro: {
            name: "Classe de Companheiro & Avançada (11 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 11 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 11, cat: "III. Servindo", title: "1. Ação Comunitária", desc: "Planejar e dedicar pelo menos duas horas servindo à comunidade.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-heart" },
                { id: 12, cat: "III. Servindo", title: "2. Projeto da Igreja", desc: "Participar de um projeto que beneficiará sua comunidade ou igreja.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-church" },
                { id: 13, cat: "IV. Amizade", title: "1. Respeito às Diferenças", desc: "Conversar sobre como respeitar pessoas de diferentes culturas, raça e sexo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-users" },
                { id: 14, cat: "V. Saúde", title: "1. Verso de Aptidão Física", desc: "Memorizar e explicar I Coríntios 9:24-27.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-dumbbell" },
                { id: 15, cat: "V. Saúde", title: "2. Exercícios Físicos", desc: "Conversar com o líder sobre aptidão física e exercícios regulares.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-running" },
                { id: 16, cat: "V. Saúde", title: "3. Prejuízos do Cigarro", desc: "Aprender sobre os prejuízos do fumo e escrever compromisso.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-ban-smoking" },
                { id: 17, cat: "V. Saúde", title: "4. Especialidade de Saúde", desc: "Completar Natação principiante II ou Acampamento II.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-swimming" },
                { id: 18, cat: "VI. Liderança", title: "1. Meditação Criativa", desc: "Dirigir ou colaborar em meditação criativa para Unidade ou Clube.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hands-praying" },
                { id: 19, cat: "VI. Liderança", title: "2. Planejamento de Excursão", desc: "Ajudar no planejamento de excursão ou acampamento com pernoite.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-map-location-dot" },
                { id: 20, cat: "VII. Natureza", title: "1. Jogos na Natureza", desc: "Participar de jogos na natureza ou caminhada ecológica por 1 hora.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-tree" },
                { id: 21, cat: "VII. Natureza", title: "2. Especialidade de Natureza", desc: "Completar Anfíbios, Aves, Pecuária, Répteis, Moluscos, Árvores ou Arbustos.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-paw" },
                { id: 22, cat: "VII. Natureza", title: "3. Diário da Criação", desc: "Fazer diário por 7 dias registrando observações da Criação.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-atlas" },
                { id: 23, cat: "VIII. Acampamento", title: "1. Pontos Cardeais e Rosa dos Ventos", desc: "Descobrir pontos cardeais sem bússola e desenhar Rosa dos Ventos.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-compass" },
                { id: 24, cat: "VIII. Acampamento", title: "2. Relatório de Acampamento", desc: "Participar de acampamento de fim de semana e fazer relatório.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-campground" },
                { id: 25, cat: "VIII. Acampamento", title: "3. Nós Avançados", desc: "Aprender ou recapitular nós: Oito, Volta do salteador, Duplo, Caminhoneiro, etc.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-rope" },
                { id: 26, cat: "IX. Estilo de Vida", title: "1. Artes Manuais", desc: "Completar especialidade não realizada em Artes e habilidades manuais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-palette" },
                { id: 31, cat: "X. Avançada", title: "5. Caminhada de 6 km", desc: "Participar de caminhada de 6 km e preparar relatório.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-hiking" },
                { id: 32, cat: "X. Avançada", title: "6. Saúde e Prevenção", desc: "Assistir curso antitabaco, filmes de saúde ou elaborar cartaz antidrogas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield-heart" },
                { id: 33, cat: "X. Avançada", title: "7. Aves e Árvores Nativas", desc: "Identificar e descrever 12 aves nativas e 12 árvores nativas.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 35, cat: "X. Avançada", title: "9. Refeição em Fogueira", desc: "Preparar uma refeição em fogueira durante acampamento.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire" },
                { id: 36, cat: "X. Avançada", title: "10. Quadro de 15 Nós", desc: "Preparar um quadro com 15 nós diferentes.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-list-check" },
                { id: 37, cat: "X. Avançada", title: "11. Excursionismo com Mochila", desc: "Completar a especialidade de Excursionismo pedestre com mochila.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-backpack" },
                { id: 38, cat: "X. Avançada", title: "12. Especialidade Extra", desc: "Completar especialidade não realizada em Habilidades domésticas, Ciência/saúde, etc.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-certificate" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Voto do Desbravador", desc: "Ilustrar de forma criativa o significado do Voto do Desbravador.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-award" },
                { id: 4, cat: "I. Gerais", title: "4. Livro do Ano", desc: "Ler o livro do Curso de Leitura do ano e escrever um parágrafo sobre o que mais chamou atenção.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro Um Simples Lanche", desc: "Ler o livro Um simples lanche.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "I. Gerais", title: "6. Classe Bíblica", desc: "Participar ativamente da Classe Bíblica do seu Clube.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bible" },
                { id: 7, cat: "II. Espiritual", title: "1. Mandamentos e NT", desc: "Conhecer os 10 Mandamentos e os 27 livros do Novo Testamento.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scroll" },
                { id: 8, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Ler e explicar: Is 41:9-10, Hb 13:5, Pv 22:6, 1 Jo 1:9, Sl 8.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 9, cat: "II. Espiritual", title: "3. Leitura Bíblica", desc: "Cumprir a leitura bíblica designada (Lv, Nm, Dt, Js, Jz, Rt, Sm, etc.).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 10, cat: "II. Espiritual", title: "4. Temas de Jesus", desc: "Estudar parábola, milagre, Sermão da Montanha ou Segunda Vinda.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-chalkboard" },
                { id: 27, cat: "X. Avançada", title: "1. Bandeira Nacional", desc: "Composição, significado e uso correto da Bandeira Nacional.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-flag" },
                { id: 28, cat: "X. Avançada", title: "2. Primeira Visão", desc: "Ler primeira visão de Ellen White (Primeiros Escritos) e discutir profetas.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-eye" },
                { id: 29, cat: "X. Avançada", title: "3. Atividade Missionária", desc: "Participar de atividade missionária ou comunitária com um amigo.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-group" },
                { id: 30, cat: "X. Avançada", title: "4. Respeito aos Pais", desc: "Conversar sobre respeito aos pais e listar como cuidam de você.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-house-chimney" },
                { id: 34, cat: "X. Avançada", title: "8. Cerimônias do Clube", desc: "Participar de cerimônias (investidura, admissão, etc.) e sugerir ideias.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-medal" }
            ]
        },
        pesquisador: {
            name: "Classe de Pesquisador & Avançada (12 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 12 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 11, cat: "III. Servindo", title: "1. Projetos Comunitários", desc: "Conhecer projetos comunitários da cidade e participar de pelo menos um.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-hand" },
                { id: 12, cat: "III. Servindo", title: "2. Atividades Missionárias", desc: "Participar em três atividades missionárias da igreja.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-church" },
                { id: 13, cat: "IV. Amizade", title: "1. Pressão de Grupo", desc: "Participar de debate ou representação sobre pressão de grupo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-users" },
                { id: 14, cat: "IV. Amizade", title: "2. Órgão Público", desc: "Visitar órgão público e descobrir utilidade do Clube para comunidade.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-building-columns" },
                { id: 15, cat: "V. Saúde", title: "1. Estilo de Vida sem Álcool", desc: "Texto pessoal ou discussão sobre efeitos do álcool e drogas.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-ban" },
                { id: 16, cat: "VI. Liderança", title: "1. Cerimônia de Abertura", desc: "Dirigir cerimônia de abertura semanal ou Escola Sabatina.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-podium" },
                { id: 17, cat: "VI. Liderança", title: "2. Organizar Classe Bíblica", desc: "Ajudar a organizar a Classe Bíblica do Clube.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-people-group" },
                { id: 18, cat: "VII. Natureza", title: "1. Constelações", desc: "Identificar estrela Alfa de Centauro e Órion (significado espiritual).", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-star" },
                { id: 19, cat: "VII. Natureza", title: "2. Especialidade de Natureza", desc: "Completar Astronomia, Cactos, Climatologia, Flores ou Rastreio.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-leaf" },
                { id: 20, cat: "VIII. Acampamento", title: "1. Segredos e Refeições", desc: "Apresentar 6 segredos para acampamento, acampar e cozinhar 2 refeições.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-campground" },
                { id: 21, cat: "VIII. Acampamento", title: "2. Especialidade de Acampamento/Socorros", desc: "Completar Acampamento III ou Primeiros socorros - básico.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-kit-medical" },
                { id: 22, cat: "VIII. Acampamento", title: "3. Bússola e GPS", desc: "Usar bússola ou GPS para encontrar endereços na zona urbana.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-location-crosshairs" },
                { id: 23, cat: "IX. Estilo de Vida", title: "1. Artes Manuais", desc: "Completar especialidade não realizada em Artes e habilidades manuais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-palette" },
                { id: 26, cat: "X. Avançada", title: "3. Convidar Amigo", desc: "Convidar pessoa para Clube, Classe Bíblica ou Pequeno Grupo.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-plus" },
                { id: 28, cat: "X. Avançada", title: "5. Caminhada de 10 km", desc: "Participar de caminhada de 10 km com lista de equipamentos e calçados.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-hiking" },
                { id: 29, cat: "X. Avançada", title: "6. Evento Especial", desc: "Participar na organização de evento do Clube (Investidura, Dia Mundial, etc.).", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-calendar-days" },
                { id: 30, cat: "X. Avançada", title: "7. Pegadas de Animais", desc: "Identificar 6 pegadas e fazer 3 modelos em gesso/biscuit.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-paw" },
                { id: 31, cat: "X. Avançada", title: "8. Amarras e Móvel", desc: "Fazer 4 amarras básicas e construir móvel de acampamento.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hammer" },
                { id: 32, cat: "X. Avançada", title: "9. Cardápio Vegetariano", desc: "Planejar cardápio vegetariano para acampamento de 3 dias.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-carrot" },
                { id: 33, cat: "X. Avançada", title: "10. Comunicação Alternativa", desc: "Enviar e receber mensagem por semáforo, Morse, Libras ou Braille.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-signal" },
                { id: 34, cat: "X. Avançada", title: "11. Especialidade Extra", desc: "Completar especialidade em Domésticas, Ciência/saúde, Missionárias ou Agrícolas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-certificate" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Significado da Lei", desc: "Demonstrar compreensão da Lei do Desbravador (representação, debate ou redação).", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scale-balanced" },
                { id: 4, cat: "I. Gerais", title: "4. Livro do Ano", desc: "Ler livro do Curso de Leitura e escrever dois parágrafos de resumo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro Além da Magia", desc: "Ler o livro Além da magia.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "I. Gerais", title: "6. Classe Bíblica", desc: "Participar ativamente da Classe Bíblica do seu Clube.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bible" },
                { id: 7, cat: "II. Espiritual", title: "1. Levítico 11", desc: "Regras de alimentos comestíveis e não comestíveis.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-utensils" },
                { id: 8, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Explicar Ec 12:13-14, Rm 6:23, Ap 1:3, Is 43:1-2, Sl 51:10, Sl 16.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 9, cat: "II. Espiritual", title: "3. Leitura Bíblica", desc: "Cumprir leitura bíblica designada (Reis, Crônicas, Esdras, Neemias, Ester, Jó, Salmos, Provérbios, Eclesiastes).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 10, cat: "II. Espiritual", title: "4. Histórias de Salvação", desc: "Estudar Nicodemos, Mulher Samaritana, Bom Samaritano, Filho Pródigo ou Zaqueu.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-heart" },
                { id: 24, cat: "X. Avançada", title: "1. Bandeira e Bandeirim", desc: "Usar de forma adequada a bandeira dos Desbravadores e bandeirim.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-flag" },
                { id: 25, cat: "X. Avançada", title: "2. Pioneiros e Missão", desc: "Ler história de J. N. Andrews e discutir Grande Comissão.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-globe" },
                { id: 27, cat: "X. Avançada", title: "4. Asseio ou Família", desc: "Completar especialidade de Asseio e cortesia cristã ou Vida familiar.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-house-user" }
            ]
        },
        pioneiro: {
            name: "Classe de Pioneiro & Avançada (13 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 13 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 12, cat: "III. Servindo", title: "1. Projetos Missionários", desc: "Participar em dois projetos missionários definidos pelo Clube.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-heart" },
                { id: 13, cat: "III. Servindo", title: "2. Projeto Comunitário", desc: "Trabalhar em projeto comunitário da igreja, escola ou comunidade.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-people-roof" },
                { id: 15, cat: "V. Saúde", title: "1. Programa de Exercícios", desc: "Preparar programa de exercícios diários e compromisso de aptidão física.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-heart-pulse" },
                { id: 17, cat: "VI. Liderança", title: "1. Seminário de Igreja", desc: "Assistir seminário de Ministério Pessoal ou Evangelismo.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-chalkboard-user" },
                { id: 18, cat: "VI. Liderança", title: "2. Atividade Social", desc: "Participar de atividade social de sua igreja.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-champagne-glasses" },
                { id: 19, cat: "VII. Natureza", title: "1. Dilúvio e Fósseis", desc: "Estudar a história do dilúvio e o processo de fossilização.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bone" },
                { id: 20, cat: "VII. Natureza", title: "2. Especialidade de Natureza", desc: "Completar especialidade em Estudo da natureza não realizada anteriormente.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-leaf" },
                { id: 21, cat: "VIII. Acampamento", title: "1. Fogo Refletor", desc: "Fazer um fogo refletor e demonstrar seu uso.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire" },
                { id: 22, cat: "VIII. Acampamento", title: "2. Acampamento e Mochila", desc: "Acampamento de fim de semana arrumando bolsa/mochila apropriadamente.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-backpack" },
                { id: 23, cat: "VIII. Acampamento", title: "3. Resgate Básico", desc: "Completar a especialidade de Resgate básico.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-suitcase-medical" },
                { id: 24, cat: "IX. Estilo de Vida", title: "1. Especialidade Extra", desc: "Completar especialidade em Missionárias/comunitárias, Profissionais ou Agrícolas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-briefcase" },
                { id: 25, cat: "X. Avançada", title: "1. Cidadania Cristã", desc: "Completar a especialidade de Cidadania cristã.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-earth-americas" },
                { id: 27, cat: "X. Avançada", title: "3. Desafio de Trilha/Esporte", desc: "Caminhar 10km, cavalgar 2km, pedalar 15km, nadar 200m ou correr 1500m (relatório de 2 páginas).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-biking" },
                { id: 28, cat: "X. Avançada", title: "4. Mapa e Bússola", desc: "Completar a especialidade de Mapa e bússola.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-compass" },
                { id: 29, cat: "X. Avançada", title: "5. Uso da Machadinha", desc: "Demonstrar habilidade no uso correto de uma machadinha.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-axe" },
                { id: 30, cat: "X. Avançada", title: "6. Fogueira na Chuva", desc: "Acender fogueira em dia de chuva, conseguir lenha seca e mantê-la acesa.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cloud-rain" },
                { id: 31, cat: "X. Avançada", title: "7. Sobrevivência / Sinais", desc: "Plantas comestíveis, semafórico, náutico, Libras ou Braille.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-signs-post" },
                { id: 32, cat: "X. Avançada", title: "8. Atividades Recreativas", desc: "Completar especialidade em Atividades recreativas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-basketball" },
                { id: 33, cat: "X. Avançada", title: "9. Coleções Naturais", desc: "Identificar 25 folhas, rochas, flores, borboletas ou conchas.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather-pointed" },
                { id: 34, cat: "X. Avançada", title: "10. Fogueiras e Cozinha ao Ar Livre", desc: "Completar a especialidade de Fogueiras e cozinha ao ar livre.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire-burner" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Alvo e Lema JA", desc: "Memorizar e entender o Alvo e o Lema JA.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bullseye" },
                { id: 4, cat: "I. Gerais", title: "4. Livro do Ano", desc: "Ler livro do Curso de Leitura do ano e resumi-lo em uma página.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro Expedição Galápagos", desc: "Ler o livro Expedição Galápagos.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "II. Espiritual", title: "1. Bem-Aventuranças", desc: "Memorizar e demonstrar conhecimento das Bem-Aventuranças (Sermão da Montanha).", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-mountain" },
                { id: 7, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Explicar Is 26:3, Rm 12:12, Jo 14:1-3, Sl 37:5, Fp 3:12-14, Sl 23, 1 Sm 15:22.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 8, cat: "II. Espiritual", title: "3. Conversas sobre Cristianismo", desc: "Conversar sobre cristianismo, discípulos e como ser cristão verdadeiro.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-comments" },
                { id: 9, cat: "II. Espiritual", title: "4. Inspiração da Bíblia", desc: "Estudo especial sobre inspiração, revelação e iluminação.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 10, cat: "II. Espiritual", title: "5. Convidar Pessoas", desc: "Convidar três ou mais pessoas para Classe Bíblica ou Pequeno Grupo.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-plus" },
                { id: 11, cat: "II. Espiritual", title: "6. Leitura Bíblica", desc: "Leitura bíblica (Eclesiastes, Isaías, Jeremias, Daniel, Joel, Amós, Jonas, Miqueias, Ageu, Zacarias, Malaquias, Mateus).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scroll" },
                { id: 14, cat: "IV. Amizade", title: "1. Autoestima e Relacionamentos", desc: "Debate e avaliação pessoal sobre autoestima, amizade e otimismo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-face-smile" },
                { id: 16, cat: "V. Saúde", title: "2. Estilo de Vida Adventista", desc: "Discutir vantagens do estilo de vida adventista segundo a Bíblia.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-apple-whole" },
                { id: 26, cat: "X. Avançada", title: "2. Bom Samaritano Prático", desc: "Encenar o Bom Samaritano e auxiliar de forma prática 3 pessoas.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hands-bound" }
            ]
        },
        excursionista: {
            name: "Classe de Excursionista & Avançada (14 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 14 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 12, cat: "III. Servindo", title: "1. Convidar Amigo", desc: "Convidar um amigo para atividade social de sua igreja ou Associação.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-plus" },
                { id: 13, cat: "III. Servindo", title: "2. Projeto Comunitário Completo", desc: "Participar de projeto comunitário desde o planejamento até a execução.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-list-check" },
                { id: 14, cat: "III. Servindo", title: "3. Relacionamento Juvenil", desc: "Discutir relacionamentos com vizinhos, na escola, atividades sociais e recreativas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-people-arrows" },
                { id: 15, cat: "IV. Amizade", title: "1. Autoestima e Finanças", desc: "Examinar atitudes sobre autoestima, relacionamento familiar, finanças pessoais e pressão de grupo.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-wallet" },
                { id: 16, cat: "IV. Amizade", title: "2. Recreação Especializada", desc: "Criar 5 sugestões de atividades recreativas para pessoas com necessidades específicas e organizar uma.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hands-holding-child" },
                { id: 17, cat: "V. Saúde", title: "1. Especialidade de Temperança", desc: "Completar a especialidade de Temperança.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-heart-pulse" },
                { id: 18, cat: "VI. Liderança", title: "1. Organograma da Igreja", desc: "Preparar organograma da igreja local e funções dos departamentos.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-sitemap" },
                { id: 19, cat: "VI. Liderança", title: "2. Programas da Igreja", desc: "Participar de dois programas envolvendo diferentes departamentos.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-church" },
                { id: 20, cat: "VI. Liderança", title: "3. Aventuras com Cristo", desc: "Completar a especialidade de Aventuras com Cristo.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cross" },
                { id: 21, cat: "VII. Natureza", title: "1. Nicodemos e a Lagarta", desc: "Relacionar Nicodemos com o ciclo de vida da lagarta/borboleta e significado espiritual.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bug" },
                { id: 22, cat: "VII. Natureza", title: "2. Especialidade de Natureza", desc: "Completar especialidade em Estudo da natureza não realizada anteriormente.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-leaf" },
                { id: 23, cat: "VIII. Acampamento", title: "1. Expedição de 20 km", desc: "Andar 20km em área rural/deserta com conselheiro, incluindo pernoite e anotações.", xp: 90, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-hiking" },
                { id: 24, cat: "VIII. Acampamento", title: "2. Especialidade de Pioneirias", desc: "Completar a especialidade de Pioneirias.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-tents" },
                { id: 25, cat: "IX. Estilo de Vida", title: "1. Especialidade Extra", desc: "Completar especialidade em Missionárias, Agrícolas, Ciência/saúde ou Domésticas.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-certificate" },
                { id: 27, cat: "X. Avançada", title: "2. Visita Missionária", desc: "Acompanhar pastor ou ancião em visita missionária ou estudo bíblico.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-handshake-angle" },
                { id: 28, cat: "X. Avançada", title: "3. Testemunho Juvenil", desc: "Completar a especialidade de Testemunho juvenil.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bullhorn" },
                { id: 29, cat: "X. Avançada", title: "4. Atividades de Sábado", desc: "Apresentar 5 atividades na natureza para o sábado à tarde.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-sun" },
                { id: 30, cat: "X. Avançada", title: "5. Móvel e Portal", desc: "Construir móvel de acampamento e portal para o Clube com a Unidade.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-archway" },
                { id: 32, cat: "X. Avançada", title: "7. Plantas Silvestres", desc: "Encontrar alimentos em plantas silvestres e diferenciá-las das venenosas.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-seedling" },
                { id: 33, cat: "X. Avançada", title: "8. Animais Peçonhentos", desc: "Procedimentos em caso de ferimentos por animais peçonhentos e não peçonhentos.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield-dog" },
                { id: 34, cat: "X. Avançada", title: "9. Trilhas em Terrenos", desc: "Técnicas para percorrer trilhas em desertos, florestas, pântanos e rios.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-route" },
                { id: 35, cat: "X. Avançada", title: "10. Ordem Unida", desc: "Completar a especialidade de Ordem unida.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-military-pointing" },
                { id: 36, cat: "X. Avançada", title: "11. Vida Silvestre", desc: "Completar a especialidade de Vida silvestre.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-otter" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Objetivo JA", desc: "Memorizar e explicar o significado do Objetivo JA.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bullseye" },
                { id: 4, cat: "I. Gerais", title: "4. Livro do Ano", desc: "Ler livro do Curso de Leitura do ano e resumi-lo em uma página.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro O Fim do Começo", desc: "Ler o livro O fim do começo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "II. Espiritual", title: "1. Apóstolos e Fruto do Espírito", desc: "Conhecer os 12 apóstolos e o Fruto do Espírito.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-users-line" },
                { id: 7, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Explicar Rm 8:28, Ap 21:1-3, 2 Pe 1:20-21, 1 Jo 2:14, 2 Cr 20:20, Sl 46.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 8, cat: "II. Espiritual", title: "3. O Espírito Santo", desc: "Estudar o papel do Espírito Santo no crescimento espiritual.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-dove" },
                { id: 9, cat: "II. Espiritual", title: "4. Eventos Finais", desc: "Estudar com a Unidade os eventos finais e a segunda vinda de Cristo.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cloud-sun" },
                { id: 10, cat: "II. Espiritual", title: "5. O Verdadeiro Sábado", desc: "Descobrir através da Bíblia o verdadeiro significado da observância do sábado.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-calendar-days" },
                { id: 11, cat: "II. Espiritual", title: "6. Leitura Bíblica", desc: "Leitura bíblica (Mateus, Marcos, Lucas, João, Atos).", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 26, cat: "X. Avançada", title: "1. Lei de Deus e Autoridades", desc: "Apresentação sobre respeito à Lei de Deus e autoridades civis (10 princípios morais).", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scale-balanced" },
                { id: 31, cat: "X. Avançada", title: "6. Seminário de Modéstia/Sábado", desc: "Conversar com a Unidade sobre modéstia cristã, recreação, saúde ou sábado.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-person-chalkboard" }
            ]
        },
        guia: {
            name: "Classe de Guia & Avançada (15 anos)",
            fisico: [
                { id: 1, cat: "I. Gerais", title: "1. Idade Mínima", desc: "Ter, no mínimo, 15 anos de idade.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-cake-candles" },
                { id: 2, cat: "I. Gerais", title: "2. Membro Ativo", desc: "Ser membro ativo do Clube de Desbravadores.", xp: 30, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-shield" },
                { id: 12, cat: "III. Servindo", title: "1. Visita e Adoção", desc: "Visitar doente, adotar pessoa/família em necessidade ou projeto aprovado.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-heart" },
                { id: 13, cat: "III. Servindo", title: "2. Evangelismo Pessoal", desc: "Discutir métodos de evangelismo pessoal e colocar princípios em prática.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bullhorn" },
                { id: 14, cat: "IV. Amizade", title: "1. Escolha Profissional e Namoro", desc: "Palestra sobre escolha profissional, relacionamento com pais, namoro e plano de Deus para o sexo.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-heart" },
                { id: 15, cat: "V. Saúde", title: "1. Oito Remédios Naturais", desc: "Apresentar para o Clube/Unidade sobre os 8 remédios naturais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-apple-whole" },
                { id: 16, cat: "V. Saúde", title: "2. Atividade de Temperança", desc: "Escrever poesia/artigo de saúde, corrida, leitura de Temperança (E. White) ou Nutrição.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-dumbbell" },
                { id: 17, cat: "VI. Liderança", title: "1. Organograma da Divisão", desc: "Preparar organograma estrutural da IASD na Divisão Sul-Americana.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-sitemap" },
                { id: 18, cat: "VI. Liderança", title: "2. Treinamento de Liderança", desc: "Curso para conselheiros, convenção de liderança ou 2 reuniões de diretoria.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-tie" },
                { id: 19, cat: "VI. Liderança", title: "3. Ensinar Especialidade", desc: "Planejar e ensinar no mínimo 2 requisitos de especialidade para um grupo.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-chalkboard-user" },
                { id: 20, cat: "VII. Natureza", title: "1. Infância de Jesus e a Natureza", desc: "Estudar lições da natureza na infância de Jesus (O Desejado de Todas as Nações).", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-tree" },
                { id: 21, cat: "VII. Natureza", title: "2. Ecologia ou Conservação", desc: "Completar especialidade de Ecologia ou Conservação ambiental.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-globe-americas" },
                { id: 22, cat: "VIII. Acampamento", title: "1. Pioneiria e Planejamento", desc: "Acampamento com estrutura de pioneiria, planejando levarem o necessário.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-tents" },
                { id: 23, cat: "VIII. Acampamento", title: "2. Culinária Campestre", desc: "Planejar, preparar e cozinhar três refeições ao ar livre.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-fire-burner" },
                { id: 24, cat: "VIII. Acampamento", title: "3. Móvel de Acampamento Real", desc: "Construir e utilizar móvel de acampamento em tamanho real com nós e amarras.", xp: 90, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hammer" },
                { id: 25, cat: "VIII. Acampamento", title: "4. Especialidade de Mestrado", desc: "Completar especialidade não realizada para mestrado (Aquática, Esportes, etc.).", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-medal" },
                { id: 26, cat: "IX. Estilo de Vida", title: "1. Especialidade Extra", desc: "Completar especialidade em Recreativas, Ciência/saúde, Domésticas ou Profissionais.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-briefcase" },
                { id: 29, cat: "X. Avançada", title: "3. Trazer Amigos ou Evangelismo", desc: "Trazer 2 amigos para reuniões ou planejar/participar de 4 domingos de evangelismo jovem.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-user-group" },
                { id: 31, cat: "X. Avançada", title: "5. Trabalho dos Diáconos", desc: "Observar trabalho dos diáconos por 2 meses (propriedade, lava-pés, batismo, dízimos/ofertas).", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-church" },
                { id: 32, cat: "X. Avançada", title: "6. Mestrado em Vida Campestre", desc: "Completar especialidade para o mestrado em Vida campestre.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-campground" },
                { id: 33, cat: "X. Avançada", title: "7. Abrigos na Natureza", desc: "Projetar 3 tipos de abrigos, explicar uso e utilizar um em acampamento.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-campground" },
                { id: 35, cat: "X. Avançada", title: "9. Liderança Campestre", desc: "Completar a especialidade de Liderança campestre.", xp: 90, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-award" },
                { id: 36, cat: "X. Avançada", title: "10. Orçamento Familiar", desc: "Completar a especialidade de Orçamento familiar.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-file-invoice-dollar" }
            ],
            espiritual: [
                { id: 3, cat: "I. Gerais", title: "3. Voto de Fidelidade", desc: "Memorizar e explicar o Voto de Fidelidade à Bíblia.", xp: 40, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-bible" },
                { id: 4, cat: "I. Gerais", title: "4. Livro do Ano", desc: "Ler livro do Curso de Leitura do ano e resumi-lo em uma página.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-open" },
                { id: 5, cat: "I. Gerais", title: "5. Livro O Livro Amargo", desc: "Ler o livro O livro amargo.", xp: 50, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book" },
                { id: 6, cat: "II. Espiritual", title: "1. Mensagens, Igrejas e Pedras", desc: "Conhecer as 3 Mensagens Angélicas, 7 Igrejas do Apocalipse e 12 Fundamentos da Nova Jerusalém.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scroll" },
                { id: 7, cat: "II. Espiritual", title: "2. Versos Bíblicos", desc: "Explicar 1 Co 13, 2 Cr 7:14, Ap 22:18-20, 2 Tm 4:6-7, Rm 8:38-39, Mt 6:33-34.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-feather" },
                { id: 8, cat: "II. Espiritual", title: "3. Dons Espirituais", desc: "Descrever dons espirituais (Paulo) e objetivos para a igreja recebe esses dons.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hands-praying" },
                { id: 9, cat: "II. Espiritual", title: "4. O Santuário", desc: "Estudar estrutura e serviço do santuário no AT e relacionar com o ministério de Jesus.", xp: 80, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-place-of-worship" },
                { id: 10, cat: "II. Espiritual", title: "5. Pioneiros Adventistas", desc: "Ler e resumir três histórias de pioneiros adventistas e contá-las no Clube/JA.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bookmark" },
                { id: 11, cat: "II. Espiritual", title: "6. Leitura Bíblica", desc: "Leitura bíblica (Atos, Romanos, Coríntios, Gálatas, Efésios, Filipenses, Colossenses, Tessalonicenses, Timóteo, etc.).", xp: 90, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-scroll" },
                { id: 27, cat: "X. Avançada", title: "1. Mordomia", desc: "Completar a especialidade de Mordomia.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-hand-holding-dollar" },
                { id: 28, cat: "X. Avançada", title: "2. O Maior Discurso de Cristo", desc: "Ler livro O maior discurso de Cristo e escrever página sobre o efeito em sua vida.", xp: 70, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-book-bible" },
                { id: 30, cat: "X. Avançada", title: "4. Influenciar Amigos", desc: "Escrever página ou palestra sobre como influenciar amigos para Cristo.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-comments" },
                { id: 34, cat: "X. Avançada", title: "8. Seminário de Temas Atuais", desc: "Seminário ou palestra sobre aborto, bullying, violência, drogas ou ISTs.", xp: 60, completed: false, note: "", attachments: [], signatureData: "", signatureName: "", icon: "fa-triangle-exclamation" }
            ]
        }
    };

    let currentClassKey = "amigo";
    let currentTab = "fisico";
    let currentQuestId = null;
    let isAdvisorMode = false;
    let tempAttachments = [];
    let tempSignatureData = "";
    let tempSignatureName = "";
    let tempProfilePhoto = "";

    let reportSignatures = {
        diretor: localStorage.getItem('dbv_sig_diretor') || "",
        regional: localStorage.getItem('dbv_sig_regional') || "",
        distrital: localStorage.getItem('dbv_sig_distrital') || "",
        instrutor: localStorage.getItem('dbv_sig_instrutor') || ""
    };

    let profile = {
        name: localStorage.getItem('dbv_name') || "",
        dob: localStorage.getItem('dbv_dob') || "",
        age: localStorage.getItem('dbv_age') || "10",
        phone: localStorage.getItem('dbv_phone') || "",
        father: localStorage.getItem('dbv_father') || "",
        mother: localStorage.getItem('dbv_mother') || "",
        cpf: localStorage.getItem('dbv_cpf') || "",
        blood: localStorage.getItem('dbv_blood') || "Não informado",
        allergies: localStorage.getItem('dbv_allergies') || "",
        address: localStorage.getItem('dbv_address') || "",
        photo: localStorage.getItem('dbv_photo') || ""
    };

    let playerXp = parseInt(localStorage.getItem('dbv_player_xp')) || 0;
    const ranks = [
        { minXp: 0, title: "Aspirante" },
        { minXp: 300, title: "Recruta Firme" },
        { minXp: 700, title: "Explorador Ativo" },
        { minXp: 1200, title: "Guardião da Lei" },
        { minXp: 2000, title: "Líder Investido 🌟" }
    ];

    const MASTER_QR_SECRET = "DBV-LR-AUTORIZADO-2026";
    let html5QrCode = null;

    if (navigator.storage && navigator.storage.persist) {
        navigator.storage.persist().catch(() => {});
    }

    function normalizeAttachments(savedQ) {
        if (Array.isArray(savedQ.attachments)) {
            return savedQ.attachments.map(item => ({
                data: item.data || "",
                name: item.name || "Comprovante",
                isImage: item.isImage !== undefined ? item.isImage : (item.data || "").startsWith('data:image')
            })).filter(item => item.data);
        }
        if (savedQ.fileData) {
            return [{
                data: savedQ.fileData,
                name: savedQ.fileName || "Comprovante",
                isImage: savedQ.fileData.startsWith('data:image')
            }];
        }
        return [];
    }

    function checkAppActivation() {
        const isActivated = localStorage.getItem('dbv_app_activated');
        const modal = document.getElementById('activationModal');

        if (isActivated !== "true") {
            if (modal) {
                modal.classList.remove('hidden');
                modal.style.display = 'flex';
            }
            return false;
        }
        if (modal) modal.style.display = 'none';
        return true;
    }

    function startQrScanner() {
        if (typeof Html5Qrcode === "undefined") {
            alert("O leitor de QR Code externo não carregou porque o aparelho está sem internet no momento. Conecte-se apenas uma vez para validar o QR Code inicial.");
            return;
        }

        document.getElementById('activationFormArea').classList.add('hidden');
        document.getElementById('qr-reader-container').classList.remove('hidden');

        if (html5QrCode) {
            html5QrCode.clear().catch(e => {});
        }

        html5QrCode = new Html5Qrcode("reader");
        const qrConfig = { fps: 10, qrbox: { width: 220, height: 220 } };

        html5QrCode.start(
            { facingMode: "environment" },
            qrConfig,
            (decodedText) => {
                const codigoLido = decodedText.trim();

                html5QrCode.stop().then(() => {
                    html5QrCode.clear();

                    if (codigoLido.startsWith("DBV-LR-AUTORIZADO-") || codigoLido === MASTER_QR_SECRET) {
                        localStorage.setItem('dbv_app_activated', "true");
                        localStorage.setItem('dbv_active_license_token', codigoLido);

                        const modal = document.getElementById('activationModal');
                        if (modal) {
                            modal.classList.add('hidden');
                            modal.style.display = 'none';
                        }

                        alert(`🌟 Aplicativo ativado via QR Code!\nToken: ${codigoLido}`);
                        initApp();
                    } else {
                        alert("QR Code inválido! Este código não pertence à Liderança autorizada.");
                        document.getElementById('qr-reader-container').classList.add('hidden');
                        document.getElementById('activationFormArea').classList.remove('hidden');
                    }
                }).catch(err => console.error("Erro ao parar leitor:", err));
            },
            () => {}
        ).catch(() => {
            alert("Não foi possível acessar a câmera. Verifique as permissões do aplicativo no Android.");
            stopQrScanner();
        });
    }

    function stopQrScanner() {
        if (html5QrCode) {
            html5QrCode.stop().then(() => {
                html5QrCode.clear();
                document.getElementById('qr-reader-container').classList.add('hidden');
                document.getElementById('activationFormArea').classList.remove('hidden');
            }).catch(() => {
                document.getElementById('qr-reader-container').classList.add('hidden');
                document.getElementById('activationFormArea').classList.remove('hidden');
            });
        } else {
            document.getElementById('qr-reader-container').classList.add('hidden');
            document.getElementById('activationFormArea').classList.remove('hidden');
        }
    }

    function initApp() {
        if (!checkAppActivation()) return;

        if (!profile.name || profile.name.trim() === "") {
            profile.name = "Desbravador(a)";
            profile.age = "10";
            profile.blood = "Não informado";
        }
        loadAllClassesProgress();
        updatePlayerHUD();
        renderMap();
    }

    function changeActiveClasse(key) {
        if (!checkAppActivation()) return;
        currentClassKey = key;
        document.getElementById('headerClassName').innerText = "CLASSES DE AMIGO À GUIA";
        document.querySelectorAll('.repClassNameBadge').forEach(el => el.innerText = classesData[key].name);
        renderMap();
    }

    function switchTab(tab) {
        if (!checkAppActivation()) return;
        currentTab = tab;
        const btnFisico = document.getElementById('btnTabFisico');
        const btnEspiritual = document.getElementById('btnTabEspiritual');
        const mapBadge = document.getElementById('mapTitleBadge');

        if (tab === 'fisico') {
            btnFisico.className = "btn btn-tab btn-amber";
            btnEspiritual.className = "btn btn-tab btn-slate";
            mapBadge.innerHTML = '<i class="fa-solid fa-person-hiking"></i> Trilha Física e Prática';
        } else {
            btnEspiritual.className = "btn btn-tab btn-blue";
            btnFisico.className = "btn btn-tab btn-slate";
            mapBadge.innerHTML = '<i class="fa-solid fa-book-bible"></i> Trilha Espiritual e de Leitura';
        }
        renderMap();
    }

    function loadAllClassesProgress() {
        for (let key in classesData) {
            ['fisico', 'espiritual'].forEach(tab => {
                const saved = localStorage.getItem(`dbv_class_data_${key}_${tab}`);
                if (saved) {
                    try {
                        const data = JSON.parse(saved);
                        data.forEach(savedQ => {
                            const q = classesData[key][tab].find(item => item.id === savedQ.id);
                            if (q) {
                                q.completed = savedQ.completed;
                                q.note = savedQ.note || "";
                                q.attachments = normalizeAttachments(savedQ);
                                q.signatureData = savedQ.signatureData || "";
                                q.signatureName = savedQ.signatureName || "";
                            }
                        });
                    } catch (e) {
                        console.error("Erro ao carregar progresso:", e);
                    }
                }
            });
        }
    }

    function saveProgress() {
        const currentQuests = classesData[currentClassKey][currentTab];
        const dataToSave = currentQuests.map(q => ({
            id: q.id,
            completed: q.completed,
            note: q.note,
            attachments: q.attachments || [],
            signatureData: q.signatureData,
            signatureName: q.signatureName
        }));

        try {
            localStorage.setItem(`dbv_class_data_${currentClassKey}_${currentTab}`, JSON.stringify(dataToSave));
            localStorage.setItem('dbv_player_xp', playerXp);
        } catch (e) {
            alert("Atenção: O espaço de armazenamento local ficou cheio. Salve um backup ou remova alguma foto para liberar espaço.");
            console.error(e);
        }

        updatePlayerHUD();
        renderMap();
    }

    function buildBackupObject() {
        const backupPayload = {
            version: "2.2-offline",
            exportedAt: new Date().toISOString(),
            activation: {
                activated: localStorage.getItem('dbv_app_activated') || "true",
                token: localStorage.getItem('dbv_active_license_token') || MASTER_QR_SECRET
            },
            profile: profile,
            playerXp: playerXp,
            reportSignatures: reportSignatures,
            classesProgress: {}
        };

        for (let key in classesData) {
            backupPayload.classesProgress[key] = {
                fisico: classesData[key].fisico.map(q => ({
                    id: q.id,
                    completed: q.completed,
                    note: q.note,
                    attachments: q.attachments || [],
                    signatureData: q.signatureData,
                    signatureName: q.signatureName
                })),
                espiritual: classesData[key].espiritual.map(q => ({
                    id: q.id,
                    completed: q.completed,
                    note: q.note,
                    attachments: q.attachments || [],
                    signatureData: q.signatureData,
                    signatureName: q.signatureName
                }))
            };
        }

        return backupPayload;
    }

    function exportBackupFile() {
        if (!checkAppActivation()) return;

        try {
            const backupPayload = buildBackupObject();
            const jsonStr = JSON.stringify(backupPayload, null, 2);
            const safeName = (profile.name || "desbravador").replace(/[^a-zA-Z0-9_-]/g, "_");
            const fileName = `backup_dbv_${safeName}.json`;

            if (window.AndroidBackup && typeof window.AndroidBackup.saveBackupFile === "function") {
                window.AndroidBackup.saveBackupFile(fileName, jsonStr);
                return;
            }

            const blob = new Blob([jsonStr], { type: "application/json" });
            const url = URL.createObjectURL(blob);

            const a = document.createElement('a');
            a.href = url;
            a.download = fileName;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);

            setTimeout(() => URL.revokeObjectURL(url), 1000);
            alert("✅ Backup gerado com sucesso! Verifique a pasta de Downloads do aparelho.");
        } catch (err) {
            console.error("Erro ao exportar backup:", err);
            alert("Não foi possível gerar o backup: " + (err && err.message ? err.message : "erro desconhecido"));
        }
    }

    function importBackupFile(event) {
        const file = event.target.files[0];
        if (!file) return;

        const reader = new FileReader();
        reader.onload = function(e) {
            try {
                const parsed = JSON.parse(e.target.result);
                if (!parsed || !parsed.classesProgress) {
                    alert("Arquivo de backup inválido.");
                    return;
                }

                if (parsed.profile) {
                    profile = { ...profile, ...parsed.profile };
                    localStorage.setItem('dbv_name', profile.name || "");
                    localStorage.setItem('dbv_dob', profile.dob || "");
                    localStorage.setItem('dbv_age', profile.age || "10");
                    localStorage.setItem('dbv_phone', profile.phone || "");
                    localStorage.setItem('dbv_father', profile.father || "");
                    localStorage.setItem('dbv_mother', profile.mother || "");
                    localStorage.setItem('dbv_cpf', profile.cpf || "");
                    localStorage.setItem('dbv_blood', profile.blood || "Não informado");
                    localStorage.setItem('dbv_allergies', profile.allergies || "");
                    localStorage.setItem('dbv_address', profile.address || "");
                    localStorage.setItem('dbv_photo', profile.photo || "");
                }

                if (typeof parsed.playerXp === "number") {
                    playerXp = parsed.playerXp;
                    localStorage.setItem('dbv_player_xp', playerXp);
                }

                if (parsed.reportSignatures) {
                    reportSignatures = { ...reportSignatures, ...parsed.reportSignatures };
                    ['diretor', 'regional', 'distrital', 'instrutor'].forEach(role => {
                        localStorage.setItem(`dbv_sig_${role}`, reportSignatures[role] || "");
                    });
                }

                for (let key in parsed.classesProgress) {
                    if (!classesData[key]) continue;
                    ['fisico', 'espiritual'].forEach(tab => {
                        const savedList = parsed.classesProgress[key][tab] || [];
                        localStorage.setItem(`dbv_class_data_${key}_${tab}`, JSON.stringify(savedList));
                        savedList.forEach(savedQ => {
                            const q = classesData[key][tab].find(item => item.id === savedQ.id);
                            if (q) {
                                q.completed = !!savedQ.completed;
                                q.note = savedQ.note || "";
                                q.attachments = normalizeAttachments(savedQ);
                                q.signatureData = savedQ.signatureData || "";
                                q.signatureName = savedQ.signatureName || "";
                            }
                        });
                    });
                }

                updatePlayerHUD();
                renderMap();
                alert("✅ Backup restaurado com sucesso!");
            } catch (err) {
                console.error(err);
                alert("Erro ao ler o arquivo de backup.");
            }
            event.target.value = "";
        };
        reader.readAsText(file);
    }

    function updatePlayerHUD() {
        document.getElementById('headerPlayerName').innerText = profile.name ? profile.name : "Clique para Cadastrar";
        const phoneInfo = profile.phone ? ` | Cel: ${profile.phone}` : "";
        document.getElementById('headerPlayerAge').innerText = `Idade: ${profile.age} anos | Sangue: ${profile.blood}${phoneInfo}`;
        document.getElementById('playerXp').innerText = playerXp;

        let currentRank = ranks[0].title;
        let nextXpGoal = 500;
        for (let i = 0; i < ranks.length; i++) {
            if (playerXp >= ranks[i].minXp) {
                currentRank = ranks[i].title;
                nextXpGoal = ranks[i+1] ? ranks[i+1].minXp : ranks[i].minXp + 400;
            }
        }

        document.getElementById('playerRank').innerText = `Patente: ${currentRank}`;
        document.getElementById('nextLevelXp').innerText = nextXpGoal;
        const percentage = Math.min(100, (playerXp / nextXpGoal) * 100);
        document.getElementById('xpBar').style.width = `${percentage}%`;
    }

    function renderMap() {
        if (!checkAppActivation()) return;
        const container = document.getElementById('questMap');
        container.innerHTML = '<div class="map-path-line no-print"></div>';

        const quests = classesData[currentClassKey][currentTab];
        let activeIndex = 0;
        for (let i = 0; i < quests.length; i++) {
            if (!quests[i].completed) {
                activeIndex = i;
                break;
            }
            if (i === quests.length - 1) activeIndex = i;
        }

        quests.forEach((q, index) => {
            let isUnlocked = (index === 0) || quests[index - 1].completed;

            let alignClass = "node-left";
            if (index % 2 === 1) alignClass = "node-right";
            if (index === quests.length - 1) alignClass = "node-center";

            const nodeWrapper = document.createElement('div');
            nodeWrapper.className = `quest-node-wrap ${alignClass}`;

            let nodeStateClass = "";
            let statusText = "Bloqueado";
            let statusClass = "status-lock";

            if (q.completed) {
                nodeStateClass = "node-completed";
                statusText = "Concluído!";
                statusClass = "status-done";
            } else if (isUnlocked) {
                nodeStateClass = currentTab === 'fisico' ? "node-unlocked-fisico" : "node-unlocked-espiritual";
                statusText = "Disponível";
                statusClass = "status-open";
            }

            let travelerBadge = "";
            if (index === activeIndex) {
                travelerBadge = `
                    <div class="you-are-here">
                        <i class="fa-solid fa-person-hiking"></i> <b>Você está aqui</b>
                    </div>
                `;
            }

            nodeWrapper.innerHTML = `
                <div class="node-relative">
                    ${travelerBadge}
                    <div onclick="${isUnlocked ? `openModal(${q.id})` : `alert('Complete a fase anterior para desbloquear esta etapa do mapa!')`}"
                         class="map-node ${nodeStateClass}">
                        <i class="fa-solid ${q.icon}"></i>
                        <span class="node-id-badge">#${q.id}</span>
                    </div>
                </div>
                <div class="node-label-card">
                    <span class="node-cat">${q.cat}</span>
                    <span class="node-title">${q.title}</span>
                    <span class="node-status ${statusClass}">${statusText}</span>
                </div>
            `;

            container.appendChild(nodeWrapper);
        });
    }

    function updateProfilePhotoUI() {
        const img = document.getElementById('imgProfilePhotoPreview');
        const placeholder = document.getElementById('profilePhotoPlaceholder');
        const removeRow = document.getElementById('removeProfilePhotoRow');

        if (tempProfilePhoto) {
            img.src = tempProfilePhoto;
            img.classList.remove('hidden');
            placeholder.classList.add('hidden');
            removeRow.classList.remove('hidden');
        } else {
            img.src = "";
            img.classList.add('hidden');
            placeholder.classList.remove('hidden');
            removeRow.classList.add('hidden');
            const inputEl = document.getElementById('inputProfilePhoto');
            if (inputEl) inputEl.value = "";
        }
    }

    function handleProfilePhotoCapture(event) {
        const file = event.target.files[0];
        if (!file) return;

        const reader = new FileReader();
        reader.onload = function(e) {
            const img = new Image();
            img.onload = function() {
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                const maxWidth = 360;
                const scaleSize = maxWidth / img.width;

                canvas.width = img.width > maxWidth ? maxWidth : img.width;
                canvas.height = img.width > maxWidth ? img.height * scaleSize : img.height;

                ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                tempProfilePhoto = canvas.toDataURL('image/jpeg', 0.65);
                updateProfilePhotoUI();
            };
            img.src = e.target.result;
        };
        reader.readAsDataURL(file);
    }

    function removeProfilePhoto() {
        tempProfilePhoto = "";
        updateProfilePhotoUI();
    }

    function openProfileModal() {
        if (!checkAppActivation()) return;
        document.getElementById('inputName').value = profile.name;
        document.getElementById('inputDob').value = profile.dob;
        document.getElementById('inputAge').value = profile.age + " anos";
        document.getElementById('inputPhone').value = profile.phone || "";
        document.getElementById('inputFather').value = profile.father;
        document.getElementById('inputMother').value = profile.mother;
        document.getElementById('inputCpf').value = profile.cpf;
        document.getElementById('inputBlood').value = profile.blood;
        document.getElementById('inputAllergies').value = profile.allergies;
        document.getElementById('inputAddress').value = profile.address;
        tempProfilePhoto = profile.photo || "";
        updateProfilePhotoUI();
        document.getElementById('profileModal').classList.remove('hidden');
    }

    function closeProfileModal() { document.getElementById('profileModal').classList.add('hidden'); }

    function calculateAgeFromText(val) {
        document.getElementById('inputDob').value = val;
        let parts = val.includes('/') ? val.split('/') : val.split('-');
        let year = parts.length === 3 ? parseInt(parts[parts.length - 1]) : NaN;
        if (!isNaN(year) && year > 1900 && year <= new Date().getFullYear()) {
            let age = new Date().getFullYear() - year;
            profile.age = age;
            document.getElementById('inputAge').value = age + " anos";
        } else {
            document.getElementById('inputAge').value = "10 anos";
        }
    }

    function saveProfile(event) {
        event.preventDefault();
        profile.name = document.getElementById('inputName').value.trim();
        profile.dob = document.getElementById('inputDob').value;
        profile.phone = document.getElementById('inputPhone').value.trim();
        profile.father = document.getElementById('inputFather').value.trim();
        profile.mother = document.getElementById('inputMother').value.trim();
        profile.cpf = document.getElementById('inputCpf').value.trim();
        profile.blood = document.getElementById('inputBlood').value;
        profile.allergies = document.getElementById('inputAllergies').value.trim();
        profile.address = document.getElementById('inputAddress').value.trim();
        profile.photo = tempProfilePhoto || "";

        try {
            localStorage.setItem('dbv_name', profile.name);
            localStorage.setItem('dbv_dob', profile.dob);
            localStorage.setItem('dbv_age', profile.age);
            localStorage.setItem('dbv_phone', profile.phone);
            localStorage.setItem('dbv_father', profile.father);
            localStorage.setItem('dbv_mother', profile.mother);
            localStorage.setItem('dbv_cpf', profile.cpf);
            localStorage.setItem('dbv_blood', profile.blood);
            localStorage.setItem('dbv_allergies', profile.allergies);
            localStorage.setItem('dbv_address', profile.address);
            localStorage.setItem('dbv_photo', profile.photo);
        } catch (err) {
            alert("Atenção: O espaço local ficou cheio para salvar a foto. Salve um backup ou remova fotos antigas.");
            console.error(err);
        }

        updatePlayerHUD();
        closeProfileModal();
        alert("Ficha salva com sucesso!");
    }

    function openModal(id) {
        if (!checkAppActivation()) return;
        currentQuestId = id;
        const q = classesData[currentClassKey][currentTab].find(item => item.id === id);

        document.getElementById('modalCategory').innerText = q.cat;
        document.getElementById('modalTitle').innerText = q.title;
        document.getElementById('modalDescription').innerText = q.desc;
        document.getElementById('modalXpBadge').innerText = `+${q.xp} XP`;

        document.getElementById('modalUserNote').value = q.note || "";
        tempAttachments = normalizeAttachments(q).map(item => ({ ...item }));
        updateFilePreviewUI();

        tempSignatureData = q.signatureData || "";
        tempSignatureName = q.signatureName || "";
        updateSignaturePreviewUI();

        document.getElementById('questModal').classList.remove('hidden');
    }

    function closeModal() {
        document.getElementById('questModal').classList.add('hidden');
        currentQuestId = null;
        tempAttachments = [];
        tempSignatureData = "";
        tempSignatureName = "";
    }

    function compressImageFile(file) {
        return new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const canvas = document.createElement('canvas');
                    const ctx = canvas.getContext('2d');
                    const maxWidth = 600;
                    const scaleSize = maxWidth / img.width;

                    canvas.width = img.width > maxWidth ? maxWidth : img.width;
                    canvas.height = img.width > maxWidth ? img.height * scaleSize : img.height;

                    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    resolve({
                        data: canvas.toDataURL('image/jpeg', 0.5),
                        name: file.name,
                        isImage: true
                    });
                };
                img.onerror = reject;
                img.src = e.target.result;
            };
            reader.onerror = reject;
            reader.readAsDataURL(file);
        });
    }

    function readPdfFile(file) {
        return new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = function(e) {
                resolve({
                    data: e.target.result,
                    name: file.name,
                    isImage: false
                });
            };
            reader.onerror = reject;
            reader.readAsDataURL(file);
        });
    }

    async function handleFileUpload(event) {
        const files = Array.from(event.target.files || []);
        if (files.length === 0) return;

        for (const file of files) {
            try {
                if (file.type === 'application/pdf') {
                    const pdfItem = await readPdfFile(file);
                    tempAttachments.push(pdfItem);
                } else {
                    const imgItem = await compressImageFile(file);
                    tempAttachments.push(imgItem);
                }
            } catch (err) {
                console.error("Erro ao processar arquivo:", err);
                alert(`Não foi possível anexar o arquivo ${file.name}.`);
            }
        }

        event.target.value = "";
        updateFilePreviewUI();
    }

    function updateFilePreviewUI() {
        const container = document.getElementById('filePreviewContainer');
        const gallery = document.getElementById('attachmentsGallery');
        const info = document.getElementById('filePreviewInfo');
        const badge = document.getElementById('attachmentsCountBadge');

        const count = tempAttachments.length;
        badge.innerText = `${count} ${count === 1 ? 'anexo' : 'anexos'}`;

        if (count > 0) {
            container.classList.remove('hidden');
            info.innerHTML = `<i class="fa-solid fa-check"></i> ${count} ${count === 1 ? 'comprovante anexado' : 'comprovantes anexados'}!`;
            gallery.innerHTML = "";

            tempAttachments.forEach((item, index) => {
                const card = document.createElement('div');
                card.className = "gallery-card";

                if (item.isImage || (item.data || "").startsWith('data:image')) {
                    card.innerHTML = `
                        <img src="${item.data}" alt="${item.name}">
                        <span style="font-size: 10px; color: #cbd5e1; max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">${item.name}</span>
                        <button type="button" onclick="removeSingleFile(${index})" style="background: none; border: none; color: #f87171; font-size: 10px; text-decoration: underline; cursor: pointer;">Remover</button>
                    `;
                } else {
                    card.innerHTML = `
                        <div style="height: 64px; width: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; background-color: #0f172a; border-radius: 6px; color: #60a5fa;">
                            <i class="fa-solid fa-file-pdf" style="font-size: 18px;"></i>
                            <span style="font-size: 9px; font-weight: 700;">PDF</span>
                        </div>
                        <span style="font-size: 10px; color: #cbd5e1; max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">${item.name}</span>
                        <button type="button" onclick="removeSingleFile(${index})" style="background: none; border: none; color: #f87171; font-size: 10px; text-decoration: underline; cursor: pointer;">Remover</button>
                    `;
                }

                gallery.appendChild(card);
            });
        } else {
            container.classList.add('hidden');
            gallery.innerHTML = "";
            document.getElementById('modalFileUpload').value = "";
        }
    }

    function removeSingleFile(index) {
        tempAttachments.splice(index, 1);
        updateFilePreviewUI();
    }

    function removeAllFiles() {
        tempAttachments = [];
        updateFilePreviewUI();
    }

    function handleSignatureCameraCapture(event) {
        const file = event.target.files[0];
        if (!file) return;

        const pass = prompt("🔒 Área Restrita: Insira a senha do Líder para validar a Assinatura Digital:");
        if (pass !== "lider123") {
            alert("Senha incorreta! O envio da assinatura foi cancelado.");
            event.target.value = "";
            return;
        }

        const reader = new FileReader();
        reader.onload = function(e) {
            const img = new Image();
            img.onload = function() {
                const canvas = document.createElement('canvas');
                const ctx = canvas.getContext('2d');
                const maxDim = 400;
                let w = img.width;
                let h = img.height;
                if (w > h) { if (w > maxDim) { h *= maxDim / w; w = maxDim; } }
                else { if (h > maxDim) { w *= maxDim / h; h = maxDim; } }

                canvas.width = w;
                canvas.height = h;
                ctx.drawImage(img, 0, 0, w, h);

                const imgData = ctx.getImageData(0, 0, canvas.width, canvas.height);
                const data = imgData.data;
                for (let i = 0; i < data.length; i += 4) {
                    if (data[i] > 200 && data[i+1] > 200 && data[i+2] > 200) {
                        data[i+3] = 0;
                    }
                }
                ctx.putImageData(imgData, 0, 0);

                tempSignatureData = canvas.toDataURL('image/png');
                tempSignatureName = file.name.replace(/\.[^/.]+$/, "") + "_assinatura.png";
                updateSignaturePreviewUI();
                alert("Assinatura salva, limpa e convertida para PNG!");
            };
            img.src = e.target.result;
        };
        reader.readAsDataURL(file);
    }

    function updateSignaturePreviewUI() {
        const container = document.getElementById('signaturePreviewContainer');
        const img = document.getElementById('imgSignaturePreview');
        const badge = document.getElementById('signatureStatusBadge');

        if (tempSignatureData) {
            container.classList.remove('hidden');
            img.src = tempSignatureData;
            badge.innerText = "Assinado";
            badge.style.color = "#34d399";
        } else {
            container.classList.add('hidden');
            img.src = "";
            badge.innerText = "Pendente";
            badge.style.color = "#f87171";
            const inputField = document.getElementById('modalSignatureUpload');
            if (inputField) inputField.value = "";
        }
    }

    function removeSignature() {
        const pass = prompt("🔒 Insira a senha do Líder para remover a Assinatura Digital:");
        if (pass !== "lider123") {
            alert("Senha incorreta!");
            return;
        }
        tempSignatureData = "";
        tempSignatureName = "";
        updateSignaturePreviewUI();
    }

    function handleReportSignature(event, role) {
        const file = event.target.files[0];
        if (!file) return;

        const reader = new FileReader();
        reader.onload = function(e) {
            reportSignatures[role] = e.target.result;
            try {
                localStorage.setItem(`dbv_sig_${role}`, e.target.result);
            } catch (err) {}
            renderReportSignatures();
        };
        reader.readAsDataURL(file);
    }

    function renderReportSignatures() {
        const roles = ['diretor', 'regional', 'distrital', 'instrutor'];
        roles.forEach(role => {
            const previewEl = document.getElementById(`sig${role.charAt(0).toUpperCase() + role.slice(1)}Preview`);
            if (previewEl) {
                const sigData = reportSignatures[role];
                previewEl.innerHTML = sigData ? `<img src="${sigData}" alt="Assinatura ${role}">` : "";
            }
        });
    }

    function requestValidation() {
        if (!checkAppActivation()) return;
        if (currentQuestId === null) return;
        const q = classesData[currentClassKey][currentTab].find(item => item.id === currentQuestId);

        q.note = document.getElementById('modalUserNote').value.trim();
        q.attachments = tempAttachments.map(item => ({ ...item }));
        q.signatureData = tempSignatureData;
        q.signatureName = tempSignatureName;

        if (isAdvisorMode) {
            q.completed = !q.completed;
            if (q.completed) {
                playerXp += q.xp;
                triggerCelebration();
                alert(`Aprovado pelo líder! +${q.xp} XP`);
            } else {
                playerXp = Math.max(0, playerXp - q.xp);
            }
        } else {
            if (!q.completed) {
                q.completed = true;
                playerXp += q.xp;
                triggerCelebration();
                alert("Fase concluída e salva com sucesso no mapa!");
            } else {
                alert("Informações atualizadas com sucesso!");
            }
        }
        saveProgress();
        closeModal();
    }

    function playSuccessSound() {
        try {
            const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            const oscillator = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();

            oscillator.type = 'triangle';
            oscillator.frequency.setValueAtTime(523.25, audioCtx.currentTime);
            oscillator.frequency.setValueAtTime(659.25, audioCtx.currentTime + 0.1);
            oscillator.frequency.setValueAtTime(783.99, audioCtx.currentTime + 0.2);
            oscillator.frequency.setValueAtTime(1046.50, audioCtx.currentTime + 0.3);

            gainNode.gain.setValueAtTime(0.15, audioCtx.currentTime);
            gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.6);

            oscillator.connect(gainNode);
            gainNode.connect(audioCtx.destination);

            oscillator.start();
            oscillator.stop(audioCtx.currentTime + 0.6);
        } catch (e) {}
    }

    function triggerCelebration() {
        playSuccessSound();

        const container = document.body;
        const colors = ['#f59e0b', '#fbbf24', '#10b981', '#3b82f6', '#ec4899', '#8b5cf6'];
        const particleCount = 80;

        for (let i = 0; i < particleCount; i++) {
            const particle = document.createElement('div');
            particle.style.position = 'fixed';
            particle.style.left = '50%';
            particle.style.top = '50%';
            particle.style.width = `${Math.random() * 10 + 6}px`;
            particle.style.height = `${Math.random() * 10 + 6}px`;
            particle.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
            particle.style.borderRadius = Math.random() > 0.5 ? '50%' : '3px';
            particle.style.zIndex = '99999';
            particle.style.pointerEvents = 'none';

            container.appendChild(particle);

            const angle = Math.random() * Math.PI * 2;
            const velocity = Math.random() * 240 + 70;
            const destX = Math.cos(angle) * velocity;
            const destY = Math.sin(angle) * velocity - 130;

            if (particle.animate) {
                particle.animate([
                    { transform: 'translate(0, 0) scale(1)', opacity: 1 },
                    { transform: `translate(${destX}px, ${destY}px) scale(0)`, opacity: 0 }
                ], {
                    duration: Math.random() * 900 + 2000,
                    easing: 'cubic-bezier(0.25, 1, 0.5, 1)'
                }).onfinish = () => particle.remove();
            } else {
                setTimeout(() => particle.remove(), 1200);
            }
        }

        const currentQuests = classesData[currentClassKey][currentTab];
        const completedCount = currentQuests.filter(q => q.completed).length;
        const targetInterval = (currentTab === 'fisico') ? 5 : 4;

        if (completedCount > 0 && completedCount % targetInterval === 0) {
            const starsEarned = completedCount / targetInterval;
            setTimeout(() => {
                alert(`🌟 CONQUISTA DE MÉRITO DESBLOQUEADA! 🌟\n\nVocê atingiu ${completedCount} itens concluídos na trilha ${currentTab.toUpperCase()}!\nVocê ganhou uma ESTRELA AMARELA ⭐️ (Total de estrelas neste marco: ${starsEarned}).`);
            }, 1500);
        }
    }

    let currentReportType = 'fisico';

    function renderQuestAttachmentsInReport(q) {
        const items = normalizeAttachments(q);
        if (items.length === 0) return "";

        let html = `<div style="margin-top: 6px; display: flex; flex-wrap: wrap; gap: 6px; align-items: flex-start; break-inside: avoid; page-break-inside: avoid;">`;
        items.forEach(item => {
            if (item.isImage || (item.data || "").startsWith('data:image')) {
                html += `
                    <div style="border: 1px solid #cbd5e1; border-radius: 6px; padding: 3px; background-color: #ffffff; max-width: 105px; break-inside: avoid; page-break-inside: avoid;">
                        <img src="${item.data}" alt="${item.name}" style="max-height: 70px; max-width: 100%; width: auto; border-radius: 4px; object-fit: cover; display: block;">
                        <div style="font-size: 8.5px; color: #64748b; margin-top: 2px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">${item.name}</div>
                    </div>
                `;
            } else {
                html += `<div style="color: #2563eb; font-weight: 600; border: 1px solid #bfdbfe; border-radius: 6px; padding: 4px 8px; background-color: #eff6ff; font-size: 10px; break-inside: avoid; page-break-inside: avoid;"><i class="fa-solid fa-file-pdf"></i> Anexo PDF: ${item.name || 'Documento'}</div>`;
            }
        });
        html += `</div>`;
        return html;
    }

    function switchReportTab(type) {
        currentReportType = type;
        const btnFisico = document.getElementById('repTabBtnFisico');
        const btnEspiritual = document.getElementById('repTabBtnEspiritual');
        const mainTitle = document.getElementById('repMainTitle');
        const sectionTitle = document.getElementById('repSectionTitle');
        const container = document.getElementById('repQuestsContainer');

        container.innerHTML = "";
        const list = classesData[currentClassKey][type] || [];

        if (type === 'fisico') {
            btnFisico.className = "btn btn-tab btn-amber";
            btnEspiritual.className = "btn btn-tab btn-slate";
            mainTitle.innerText = "CLUBE DE DESBRAVADORES - RELATÓRIO FÍSICO E PRÁTICO";
            sectionTitle.innerText = "Progresso Físico e Prático:";
            sectionTitle.style.color = "#92400e";
        } else {
            btnEspiritual.className = "btn btn-tab btn-blue";
            btnFisico.className = "btn btn-tab btn-slate";
            mainTitle.innerText = "CLUBE DE DESBRAVADORES - RELATÓRIO ESPIRITUAL E DE LEITURA";
            sectionTitle.innerText = "Progresso Espiritual e de Leitura:";
            sectionTitle.style.color = "#1e40af";
        }

        list.forEach(q => {
            const div = document.createElement('div');
            div.className = "rep-quest-item";
            const status = q.completed
                ? '<span style="color: #059669; font-weight: 700;">[CONCLUÍDO]</span>'
                : '<span style="color: #94a3b8;">[PENDENTE]</span>';

            let inner = `<div>${status} <strong>Fase #${q.id}: ${q.title}</strong> - <span style="color: #475569;">${q.desc}</span></div>`;
            if (q.note) {
                inner += `<div style="color: #334155; font-style: italic; background-color: #f1f5f9; padding: 4px 6px; border-radius: 4px; break-inside: avoid; page-break-inside: avoid;">Resumo: ${q.note}</div>`;
            }
            inner += renderQuestAttachmentsInReport(q);
            if (q.signatureData) {
                inner += `<div class="rep-leader-sig-box"><span style="font-weight: 600; color: #854d0e;">Assinado pelo Líder:</span> <img src="${q.signatureData}" style="max-height: 36px; max-width: 100%; background-color: #ffffff; border: 1px solid #e2e8f0; padding: 2px; border-radius: 4px;"></div>`;
            }
            div.innerHTML = inner;
            container.appendChild(div);
        });
    }

    function openReportModal() {
        if (!checkAppActivation()) return;
        document.getElementById('repName').innerText = profile.name || "Não informado";
        document.getElementById('repAge').innerText = profile.age ? profile.age + " anos" : "-";
        document.getElementById('repPhone').innerText = profile.phone || "-";
        document.getElementById('repFather').innerText = profile.father || "-";
        document.getElementById('repMother').innerText = profile.mother || "-";
        document.getElementById('repCpf').innerText = profile.cpf || "-";
        document.getElementById('repBlood').innerText = profile.blood || "-";
        document.getElementById('repAllergies').innerText = profile.allergies || "Nenhuma";

        const imgRep = document.getElementById('imgRepPhoto');
        const repPlaceholder = document.getElementById('repPhotoPlaceholder');
        if (profile.photo) {
            imgRep.src = profile.photo;
            imgRep.classList.remove('hidden');
            repPlaceholder.classList.add('hidden');
        } else {
            imgRep.src = "";
            imgRep.classList.add('hidden');
            repPlaceholder.classList.remove('hidden');
        }

        document.querySelectorAll('.repClassNameBadge').forEach(el => el.innerText = classesData[currentClassKey].name);

        renderReportSignatures();
        switchReportTab('fisico');
        document.getElementById('reportModal').classList.remove('hidden');
    }

    function closeReportModal() { document.getElementById('reportModal').classList.add('hidden'); }

    function openAdvisorModal() {
        if (!checkAppActivation()) return;
        document.getElementById('advisorModal').classList.remove('hidden');
    }
    function closeAdvisorModal() { document.getElementById('advisorModal').classList.add('hidden'); document.getElementById('advisorPasswordInput').value = ""; }
    function verifyAdvisorLogin() {
        const pass = document.getElementById('advisorPasswordInput').value;
        if (pass === "lider123") {
            isAdvisorMode = true;
            alert("Modo Conselheiro ativado!");
            closeAdvisorModal();
            if (currentQuestId !== null) openModal(currentQuestId);
        } else {
            alert("Senha incorreta!");
        }
    }

    initApp();
</script>
</body>
</html>
