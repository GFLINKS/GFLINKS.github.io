<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <!-- 
    -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Relatório de Análise Operacional - Grupo Forte</title>

    <!-- Bibliotecas externas via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        if (typeof pdfjsLib !== 'undefined') {
            pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
        }
    </script>

    <style>
        :root {
            --primary-color: #0f172a;
            --accent-color: #1e40af;
            --bg-color: #f1f5f9;
            --card-bg: #ffffff;
            --text-color: #1e293b;
            --border-color: #cbd5e1;
            --danger-color: #dc2626;
            --warning-color: #d97706;
            --success-color: #16a34a;
        }

        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            -webkit-print-color-adjust: exact !important;
            print-color-adjust: exact !important;
        }

        .container {
            max-width: 860px;
            margin: 0 auto;
        }

        .controls-section {
            background-color: var(--card-bg);
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
            margin-bottom: 25px;
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
        }

        .drop-zone {
            border: 2px dashed var(--accent-color);
            padding: 22px;
            text-align: center;
            border-radius: 8px;
            cursor: pointer;
            background-color: #eff6ff;
            transition: all 0.2s ease-in-out;
        }

        .drop-zone.drag-over {
            background-color: #bfdbfe;
            border-color: #1d4ed8;
            transform: scale(1.01);
        }

        .premissas-controls {
            margin-top: 14px;
            padding: 12px;
            background-color: #f8fafc;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .premissas-controls label {
            font-size: 0.78rem;
            font-weight: bold;
            color: var(--primary-color);
            display: block;
        }

        .premissas-controls input {
            width: 100%;
            padding: 7px 10px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            margin-top: 4px;
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--primary-color);
        }

        select, button {
            width: 100%;
            padding: 10px;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            margin-top: 8px;
            font-size: 0.92rem;
        }

        .btn-main {
            background-color: var(--accent-color);
            color: white;
            font-weight: bold;
            border: none;
            cursor: pointer;
            transition: background 0.2s;
        }

        .btn-main:hover {
            background-color: #1e3a8a;
        }

        .btn-danger {
            background-color: #ef4444;
            color: white;
            border: none;
            cursor: pointer;
        }

        #report-paper {
            background-color: var(--card-bg);
            width: 794px;
            max-width: 100%;
            margin: 0 auto 30px auto;
            padding: 24px 28px;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.12);
            box-sizing: border-box;
        }

        header.report-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 3px solid var(--primary-color);
            padding-bottom: 10px;
            margin-bottom: 12px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .report-title-box {
            flex: 1;
            padding-right: 15px;
            min-width: 0;
        }

        .report-title-box h1 {
            margin: 0;
            font-size: 1.25rem;
            color: var(--primary-color);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .report-title-box p {
            margin: 3px 0 0 0;
            color: #64748b;
            font-weight: 600;
            font-size: 0.85rem;
        }

        .logo-box {
            flex-shrink: 0;
            text-align: right;
            width: 160px;
        }

        .logo-box img {
            max-height: 48px;
            max-width: 100%;
            object-fit: contain;
            display: block;
            margin-left: auto;
        }

        .risk-banner {
            padding: 8px 14px;
            border-radius: 6px;
            color: white;
            font-weight: bold;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 14px;
            font-size: 0.85rem;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .risk-critico { background-color: var(--danger-color) !important; }
        .risk-alerta { background-color: var(--warning-color) !important; }
        .risk-estavel { background-color: var(--success-color) !important; }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-bottom: 14px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .kpi-card {
            background-color: #f8fafc;
            border: 1px solid var(--border-color);
            padding: 8px 10px;
            border-radius: 6px;
            border-left: 4px solid var(--accent-color);
            box-sizing: border-box;
        }

        .kpi-card label {
            font-size: 0.68rem;
            color: #64748b;
            text-transform: uppercase;
            font-weight: bold;
            display: block;
        }

        .kpi-card .val {
            font-size: 1.15rem;
            font-weight: bold;
            color: var(--primary-color);
            margin-top: 2px;
        }

        .section-block {
            margin-bottom: 14px;
            padding-bottom: 10px;
            border-bottom: 1px solid #e2e8f0;
            width: 100%;
            box-sizing: border-box;
        }

        .section-block h2 {
            font-size: 0.95rem;
            color: var(--primary-color);
            border-left: 4px solid var(--accent-color);
            padding-left: 8px;
            margin: 0 0 6px 0;
            text-transform: uppercase;
            break-after: avoid;
            page-break-after: avoid;
        }

        .section-block p {
            margin: 3px 0;
            font-size: 0.84rem;
            line-height: 1.35;
        }

        .analysis-text {
            background-color: #f8fafc;
            padding: 8px 12px;
            border-radius: 6px;
            font-style: italic;
            margin-top: 6px;
            border: 1px solid #e2e8f0;
            font-size: 0.82rem;
        }

        /* --- ESTILOS JANELAS DE EVASÃO --- */
        .janelas-wrapper {
            border: 2px solid #1e3a8a;
            border-radius: 8px;
            margin-bottom: 14px;
            margin-top: 10px;
            background: #fff;
            overflow: hidden;
            page-break-inside: avoid;
            break-inside: avoid;
        }
        .janelas-main-title {
            background: white;
            color: #1e3a8a;
            font-weight: 900;
            font-size: 1rem;
            padding: 8px 12px 3px 12px;
            text-transform: uppercase;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .janelas-foco-banner {
            background-color: #dc2626;
            color: white;
            padding: 5px 12px;
            font-weight: bold;
            font-size: 0.82rem;
            display: flex;
            justify-content: space-between;
        }
        .janelas-cards-container {
            display: flex;
            gap: 8px;
            padding: 10px;
            background: #f8fafc;
            border-bottom: 1px solid #cbd5e1;
        }
        .janela-kpi {
            flex: 1;
            background: #fff;
            border: 1px solid #3b82f6;
            border-radius: 6px;
            padding: 6px 8px;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .janela-kpi-icon {
            font-size: 1.2rem;
            color: #1e3a8a;
        }
        .janela-kpi-data label {
            display: block;
            font-size: 0.58rem;
            color: #3b82f6;
            font-weight: bold;
            text-transform: uppercase;
        }
        .janela-kpi-data span {
            font-size: 1rem;
            font-weight: bold;
            color: #0f172a;
        }
        .janelas-body {
            display: flex;
            padding: 10px;
            gap: 12px;
        }
        .janelas-table-section {
            flex: 7;
        }
        .janelas-table-title {
            color: #1e3a8a;
            font-weight: 900;
            font-size: 0.9rem;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .janelas-table {
            width: 100%;
            border-collapse: collapse;
        }
        .janelas-table th {
            background: #eff6ff;
            color: #3b82f6;
            font-size: 0.68rem;
            padding: 5px;
            text-align: left;
            border-bottom: 2px solid #bfdbfe;
            border-top: 1px solid #bfdbfe;
            text-transform: uppercase;
        }
        .janelas-table td {
            padding: 5px;
            border-bottom: 1px solid #e2e8f0;
            font-size: 0.76rem;
        }
        .janelas-table tr {
            page-break-inside: avoid;
            break-inside: avoid;
        }
        .janelas-table tr:nth-child(even) { background: #f8fafc; }
        .badges-cell {
            display: flex;
            flex-wrap: wrap;
            gap: 4px;
        }
        .janela-badge {
            background: #fef08a; 
            color: #854d0e;
            border: 1px solid #fde047;
            padding: 2px 5px;
            border-radius: 4px;
            font-size: 0.72rem;
            font-weight: bold;
            display: inline-flex;
            align-items: center;
        }
        .janelas-side {
            flex: 3;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .side-box {
            background: #f8fafc;
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            padding: 8px;
        }
        .side-box-title {
            font-weight: 900;
            color: #0f172a;
            font-size: 0.76rem;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 4px;
        }
        .criterio-list {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            flex-direction: column;
            gap: 6px;
        }
        .criterio-item {
            display: flex;
            align-items: flex-start;
            gap: 5px;
            font-size: 0.68rem;
            color: #475569;
            line-height: 1.15;
        }
        .criterio-number {
            background: #0f172a;
            color: white;
            border-radius: 50%;
            width: 14px;
            height: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.55rem;
            font-weight: bold;
            flex-shrink: 0;
        }
        .leitura-texto {
            font-size: 0.68rem;
            color: #475569;
            line-height: 1.25;
        }
        .janela-footer {
            background: #eff6ff;
            padding: 5px 12px;
            font-size: 0.62rem;
            color: #334155;
            font-style: italic;
            border-top: 1px solid #bfdbfe;
            display: flex;
            gap: 5px;
        }

        /* --- ESTILOS NOVO BLOCO: IMPACTO COMERCIAL POTENCIAL --- */
        .impacto-wrapper {
            margin: 16px 0;
            background: #f8fafc;
            border: 1px solid #e2e8f0;
            border-radius: 10px;
            padding: 14px;
            page-break-inside: avoid;
            break-inside: avoid;
        }
        .impacto-banner {
            background-color: #dc2626;
            color: white;
            font-weight: 800;
            font-size: 0.95rem;
            padding: 10px 16px;
            border-radius: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            text-transform: uppercase;
            letter-spacing: 0.4px;
        }
        .impacto-premissas {
            font-size: 0.78rem;
            font-weight: 700;
            color: #1e3a8a;
            margin: 8px 2px 10px 2px;
        }
        .impacto-kpis {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            margin-bottom: 14px;
        }
        .impacto-kpi-card {
            background: #ffffff;
            border: 1px solid #cbd5e1;
            border-left: 6px solid #1e40af;
            border-radius: 8px;
            padding: 10px 14px;
        }
        .impacto-kpi-card label {
            display: block;
            font-size: 0.65rem;
            font-weight: 800;
            color: #334155;
            text-transform: uppercase;
            margin-bottom: 4px;
        }
        .impacto-kpi-card .val {
            font-size: 1.35rem;
            font-weight: 900;
            color: #0f172a;
        }
        .impacto-grid {
            display: flex;
            gap: 14px;
            margin-bottom: 12px;
        }
        .impacto-table-card {
            flex: 6.3;
            background: #ffffff;
            border: 1px solid #cbd5e1;
            border-radius: 10px;
            padding: 12px 14px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }
        .impacto-table-title {
            font-size: 0.92rem;
            font-weight: 900;
            color: #0f172a;
            margin-bottom: 10px;
            text-transform: uppercase;
        }
        .impacto-table {
            width: 100%;
            border-collapse: collapse;
        }
        .impacto-table th {
            text-align: left;
            font-size: 0.68rem;
            font-weight: 800;
            color: #1e40af;
            text-transform: uppercase;
            padding: 6px 8px;
            border-bottom: 1px solid #cbd5e1;
        }
        .impacto-table td {
            padding: 8px 8px;
            font-size: 0.78rem;
            color: #1e293b;
            border-bottom: 1px solid #f1f5f9;
        }
        .impacto-table tr.row-peak {
            background-color: #fef9c3 !important;
            font-weight: bold;
        }
        .impacto-table tr.row-peak td:last-child {
            color: #dc2626;
            font-weight: 900;
        }
        .impacto-total-bar {
            background-color: #0f172a;
            color: #ffffff;
            border-radius: 6px;
            padding: 9px 12px;
            margin-top: 10px;
            display: grid;
            grid-template-columns: 1.3fr 1fr 1fr 1.2fr;
            font-size: 0.78rem;
            font-weight: 800;
            align-items: center;
        }
        .impacto-side {
            flex: 3.7;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }
        .impacto-box-blue {
            background: #eff6ff;
            border: 1px solid #bfdbfe;
            border-radius: 10px;
            padding: 10px 12px;
        }
        .impacto-box-blue h4, .impacto-box-yellow h4 {
            margin: 0 0 8px 0;
            font-size: 0.82rem;
            font-weight: 900;
            color: #0f172a;
            text-transform: uppercase;
        }
        .impacto-met-list {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            flex-direction: column;
            gap: 7px;
            font-size: 0.71rem;
            color: #1e40af;
            line-height: 1.25;
        }
        .impacto-box-yellow {
            background: #fefce8;
            border: 1px solid #facc15;
            border-radius: 10px;
            padding: 10px 12px;
        }
        .impacto-exec-list {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            flex-direction: column;
            gap: 7px;
            font-size: 0.72rem;
            color: #1e293b;
            line-height: 1.25;
        }
        .impacto-next-text {
            font-size: 0.74rem;
            font-weight: 800;
            color: #0f172a;
            line-height: 1.35;
        }
        .impacto-nota {
            background: #f1f5f9;
            border: 1px solid #cbd5e1;
            border-radius: 8px;
            padding: 9px 12px;
        }
        .impacto-nota strong {
            display: block;
            font-size: 0.74rem;
            color: #0f172a;
            margin-bottom: 3px;
            text-transform: uppercase;
        }
        .impacto-nota p {
            margin: 0;
            font-size: 0.68rem;
            color: #475569;
            line-height: 1.3;
        }

        .report-images-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
            margin-top: 10px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .image-upload-card {
            border: 2px dashed #94a3b8;
            border-radius: 8px;
            padding: 8px;
            text-align: center;
            background-color: #f8fafc;
            cursor: pointer;
            transition: all 0.2s ease-in-out;
            min-height: 170px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            outline: none;
            position: relative;
            box-sizing: border-box;
        }

        .image-upload-card:hover, .image-upload-card:focus, .image-upload-card.drag-over {
            border-color: var(--accent-color);
            background-color: #eff6ff;
        }

        .image-upload-card.missing-alert {
            border-color: #ef4444;
            background-color: #fef2f2;
            animation: pulseAlert 1.5s infinite;
        }

        @keyframes pulseAlert {
            0% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.4); }
            70% { box-shadow: 0 0 0 8px rgba(239, 68, 68, 0); }
            100% { box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        .image-upload-card .card-title {
            font-size: 0.8rem;
            font-weight: bold;
            color: var(--primary-color);
            text-transform: uppercase;
            margin-bottom: 4px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #e2e8f0;
            padding-bottom: 3px;
        }

        .image-upload-card .required-badge {
            font-size: 0.62rem;
            background-color: #fef2f2;
            color: #dc2626;
            border: 1px solid #fca5a5;
            padding: 1px 4px;
            border-radius: 4px;
            font-weight: bold;
        }

        .image-upload-card .upload-placeholder {
            margin: auto;
            color: #64748b;
        }

        .image-upload-card .upload-placeholder span.icon {
            font-size: 1.6rem;
            display: block;
            margin-bottom: 2px;
        }

        .image-upload-card img.preview-img {
            max-width: 100%;
            max-height: 140px;
            object-fit: contain;
            border-radius: 4px;
            margin: 3px auto;
            display: block;
        }

        .image-upload-card .img-actions {
            font-size: 0.68rem;
            color: #2563eb;
            margin-top: 2px;
            font-weight: bold;
        }

        .charts-section {
            margin: 14px 0;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .chart-box-large {
            background: #fff;
            padding: 8px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            height: 200px;
            margin-bottom: 10px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .charts-grid-two {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .chart-box-small {
            background: #fff;
            padding: 8px;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            height: 170px;
            width: 100%;
            box-sizing: border-box;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        .audit-table-wrapper {
            width: 100%;
            margin-top: 6px;
            box-sizing: border-box;
        }

        table.data-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.74rem;
            table-layout: fixed;
        }

        table.data-table th, table.data-table td {
            border: 1px solid var(--border-color);
            padding: 4px 5px;
            text-align: left;
            word-wrap: break-word;
            overflow-wrap: break-word;
        }

        table.data-table th {
            background-color: #f1f5f9;
            color: var(--primary-color);
            font-weight: bold;
        }

        table.data-table th:nth-child(1) { width: 10%; }
        table.data-table th:nth-child(2) { width: 32%; }
        table.data-table th:nth-child(3) { width: 22%; }
        table.data-table th:nth-child(4) { width: 22%; }
        table.data-table th:nth-child(5) { width: 14%; }

        table.data-table thead {
            display: table-header-group;
        }

        table.data-table tr {
            page-break-inside: avoid;
            break-inside: avoid;
        }

        footer.report-footer {
            margin-top: 14px;
            padding-top: 8px;
            border-top: 2px solid var(--border-color);
            text-align: center;
            font-size: 0.75rem;
            color: #64748b;
            page-break-inside: avoid;
            break-inside: avoid;
        }

        @page {
            size: A4 portrait;
            margin: 6mm;
        }

        @media print {
            body { 
                background: white !important; 
                padding: 0 !important; 
                margin: 0 !important; 
            }
            .controls-section { 
                display: none !important; 
            }
            .container { 
                max-width: 100% !important; 
                width: 100% !important; 
                margin: 0 !important; 
                padding: 0 !important; 
            }
            #report-paper { 
                width: 100% !important;
                max-width: 100% !important;
                box-shadow: none !important; 
                padding: 0 !important; 
                margin: 0 !important; 
                border: none !important; 
            }
            .required-badge, .img-actions, .upload-placeholder p {
                display: none !important;
            }
            .section-block h2 {
                break-after: avoid;
                page-break-after: avoid;
            }
            .kpi-grid, .janelas-wrapper, .impacto-wrapper, .chart-box-large, .chart-box-small, .report-images-grid, .risk-banner, header.report-header, footer.report-footer, tr {
                break-inside: avoid;
                page-break-inside: avoid;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="controls-section">
        <div>
            <h3>📁 Importar Logs e Dados Brutos</h3>
            <div class="drop-zone" id="drop-zone" onclick="document.getElementById('file-input').click()">
                <strong>Clique ou arraste os seus arquivos (.CSV, .XLSX ou .PDF)</strong>
                <p style="margin:5px 0 0 0; font-size:0.83rem; color:#64748b;">Pode selecionar vários relatórios de uma só vez para unificar os dados.</p>
            </div>
            <input type="file" id="file-input" style="display:none" accept=".csv, .xlsx, .xls, .pdf" multiple onchange="handleFileSelect(event)">

            <div class="premissas-controls">
                <div>
                    <label for="input-gc-medio">📊 GC Médio (transações/hora):</label>
                    <input type="number" id="input-gc-medio" value="14" min="1" step="0.5" onchange="recalcularComPremissas()">
                </div>
                <div>
                    <label for="input-tm-medio">💰 Ticket Médio - TM (R$):</label>
                    <input type="number" id="input-tm-medio" value="11" min="0.5" step="0.5" onchange="recalcularComPremissas()">
                </div>
            </div>
        </div>

        <div>
            <h3>🗄️ Histórico de Relatórios</h3>
            <label for="dataset-select">Selecione o Dataset:</label>
            <select id="dataset-select" onchange="loadDataset(this.value)"></select>
            <button class="btn-main" id="btn-export-pdf" onclick="exportPDF()" style="margin-top: 15px;">🖨️ Imprimir / Salvar PDF</button>
            <button class="btn-danger" onclick="clearDatabase()" style="margin-top: 8px;">Limpar Histórico</button>
        </div>
    </div>

    <div id="report-paper">
        <header class="report-header">
            <div class="report-title-box">
                <h1>Relatório de Análise Operacional</h1>
                <p id="rep-subtitle">Aguardando importação de dados...</p>
            </div>
            <div class="logo-box">
                <img 
                    src="https://drive.google.com/thumbnail?id=133Pc4zyk61cwRdCbJ-NCTltaCQwITUOq&sz=w1000" 
                    id="app-logo" 
                    alt="Grupo Forte" 
                    referrerpolicy="no-referrer"
                    onerror="if(!this.dataset.triedFallback){this.dataset.triedFallback='1';this.src='https://drive.google.com/uc?export=view&id=133Pc4zyk61cwRdCbJ-NCTltaCQwITUOq';}else{this.onerror=null;this.src='logo.png';}">
            </div>
        </header>

        <div id="risk-banner" class="risk-banner risk-estavel">
            <span>SITUAÇÃO OPERACIONAL ATUAL: <span id="risk-status-text">AGUARDANDO DADOS</span></span>
            <span id="risk-score-detail">Score de Risco: -</span>
        </div>

        <div class="kpi-grid">
            <div class="kpi-card">
                <label>Total de Ocorrências</label>
                <div class="val" id="kpi-total">0</div>
            </div>
            <div class="kpi-card">
                <label>Horário de Pico Geral</label>
                <div class="val" id="kpi-peak-hour">-</div>
            </div>
            <div class="kpi-card">
                <label>Período Mais Crítico</label>
                <div class="val" id="kpi-peak-period">-</div>
            </div>
            <div class="kpi-card">
                <label>Postos / Câmeras</label>
                <div class="val" id="kpi-cameras">0</div>
            </div>
        </div>

        <div id="occurrence-sections"></div>

        <div class="charts-section">
            <div class="chart-box-large">
                <canvas id="chartHourlyPeak"></canvas>
            </div>
            <div class="charts-grid-two">
                <div class="chart-box-small">
                    <canvas id="chartPeriodDist"></canvas>
                </div>
                <div class="chart-box-small">
                    <canvas id="chartCategoryDist"></canvas>
                </div>
            </div>
        </div>

        <div class="section-block">
            <h2>Conclusões e Recomendações Estratégicas</h2>
            <div id="recommendations-box"></div>

            <!-- NOVO BLOCO INCORPORADO: IMPACTO COMERCIAL POTENCIAL -->
            <div id="commercial-impact-section"></div>

            <div class="report-images-grid">
                <div class="image-upload-card" id="upload-zone-layout" tabindex="0">
                    <div class="card-title">
                        <span>LAYOUT ANALÍTICO</span>
                        <span class="required-badge">*Obrigatório</span>
                    </div>
                    <div class="upload-placeholder" id="placeholder-layout">
                        <span class="icon">📷</span>
                        <strong>Clique, arraste ou cole (Ctrl+V)</strong>
                        <p style="margin: 4px 0 0 0; font-size:0.73rem;">Anexar imagem do Layout Analítico</p>
                    </div>
                    <img id="preview-layout" class="preview-img" style="display:none;" alt="Layout Analítico" />
                    <div class="img-actions" id="actions-layout" style="display:none;">Clique ou cole para substituir</div>
                    <input type="file" id="file-input-layout" accept="image/*" style="display:none;">
                </div>

                <div class="image-upload-card" id="upload-zone-link" tabindex="0">
                    <div class="card-title">
                        <span>DISPONIBILIDADE DO LINK</span>
                        <span class="required-badge">*Obrigatório</span>
                    </div>
                    <div class="upload-placeholder" id="placeholder-link">
                        <span class="icon">📷</span>
                        <strong>Clique, arraste ou cole (Ctrl+V)</strong>
                        <p style="margin: 4px 0 0 0; font-size:0.73rem;">Anexar imagem de Disponibilidade do Link</p>
                    </div>
                    <img id="preview-link" class="preview-img" style="display:none;" alt="Disponibilidade do Link" />
                    <div class="img-actions" id="actions-link" style="display:none;">Clique ou cole para substituir</div>
                    <input type="file" id="file-input-link" accept="image/*" style="display:none;">
                </div>
            </div>
        </div>

        <div class="section-block" style="border-bottom:none;">
            <h2>Rastreabilidade e Logs de Auditoria</h2>
            <div class="audit-table-wrapper">
                <table class="data-table" id="audit-table">
                    <thead>
                        <tr>
                            <th>ID</th>
                            <th>Câmera / Posto</th>
                            <th>Horário</th>
                            <th>Ocorrência</th>
                            <th>Checado Por</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </div>

        <footer class="report-footer">
            <div><strong>GRUPO FORTE</strong> - Segurança e Serviços</div>
        </footer>
    </div>
</div>

<script>
    /**
     * SYSTEM AUTHOR & DEVELOPER METADATA (HIDDEN):
     * Developer: Wesley Mendonça Silva
     * CPF: 38050157806
     * Email: wesley.mend4nca@gmail.com
     */
     
    const MAP_OCORRENCIAS = {
        '01': 'AUSÊNCIA DE EPI',
        '02': 'AGLOMERAÇÃO DE CLIENTES',
        '03': 'AGLOMERAÇÃO DE DELIVERY',
        '04': 'EVASÃO DO CAIXA DRIVE',
        '05': 'EVASÃO DO BALCÃO',
        '06': 'EVASÃO DO COLD',
        '07': 'CONGESTIONAMENTO',
        '08': 'INATIVIDADE',
        '09': 'ANIMAL',
        '10': 'INTRUSÃO',
        '11': 'PERMANÊNCIA',
        '12': 'MUDANÇA DE CENA',
        '13': 'DETECÇÃO DE EPI',
        '14': 'AUSÊNCIA DE VEÍCULO',
        '15': 'DETECÇÃO DE VEÍCULO'
    };

    const GLOSSARIO_HORARIOS_UNIDADES = {
        'AAH': { nome: 'AAH - CKR NEGREIROS AGENOR', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AAM': { nome: 'AAM - CKR POSTO JARDIM OCEÂNICO', abertura: '11:00', fechamento: '19:00', ab_h: 11, fech_h: 19 },
        'AAR': { nome: 'AAR - CK ESTACIONAMENTO', abertura: '11:00', fechamento: '21:00', ab_h: 11, fech_h: 21 },
        'ABA': { nome: 'ABA - CK ARACATUBA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ABC': { nome: 'ABC - CK ABC PLAZA SHOPPING - Q17', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ABR': { nome: 'ABR - CK AGUA BRANCA - VEIO DA BSP', abertura: '12:00', fechamento: '20:00', ab_h: 12, fech_h: 20 },
        'ACL': { nome: 'ACL - CK ESTACIONAMENTO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ADD': { nome: 'ADD - CK ANDRADINA', abertura: '11:00', fechamento: '21:00', ab_h: 11, fech_h: 21 },
        'ADP': { nome: 'ADP - CK OPEN MALL RIBEIRAO PRETO', abertura: '12:00', fechamento: '21:00', ab_h: 12, fech_h: 21 },
        'AE2': { nome: 'AE2 - CK ESTACIONAMENTO (VEIO RAP)', abertura: '11:00', fechamento: '19:00', ab_h: 11, fech_h: 19 },
        'AEM': { nome: 'AEM - CK ERMANO MARQUETTI EXTERNO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AFD': { nome: 'AFD - CK NA VARANDA', abertura: '12:00', fechamento: '18:00', ab_h: 12, fech_h: 18 },
        'AFL': { nome: 'AV. FARIA LIMA', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'AFO': { nome: 'ANALIA FRANCO ORQUIDEA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AFT': { nome: 'ANALIA FRANCO TULIPAS', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AGA': { nome: 'AGA - CK ESTACIONAMENTO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AIS': { nome: 'AIS - CK ESTACIONAMENTO (ERA DC)', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AJB': { nome: 'AJB - CK JARDIM BOTANICO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AJD': { nome: 'AJD - CK SAO JOSE DOS CAMPOS CENTRO', abertura: '12:00', fechamento: '19:00', ab_h: 12, fech_h: 19 },
        'ALB': { nome: 'ALAMEDA BARÃO DE LIMEIRA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ALS': { nome: 'ALAMEDA SANTOS', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'AMB': { nome: 'AMB - CK AMERICANA CENTRO', abertura: '11:00', fechamento: '20:00', ab_h: 11, fech_h: 20 },
        'AMC': { nome: 'AMC - CK AMERICANA CENTRO 2', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AND': { nome: 'AND - CK ANDORINHA SHOPPING Q01', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ANR': { nome: 'AV. NOSSA SENHORA DO REMÉDIO', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'ANZ': { nome: 'ANZ - CK ANCHIETA LESTE', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'APB': { nome: 'APB - CK APUCARANA', abertura: '12:00', fechamento: '20:00', ab_h: 12, fech_h: 20 },
        'ARI': { nome: 'ARI - CK ARICANDUVA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ARK': { nome: 'ARK - CK ARENA CORINTHIANS', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ARL': { nome: 'ARL - CK ARARAQUARA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'ARP': { nome: 'AV. RUI BARBOSA', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'ASA': { nome: 'ASA - CK ASSIS CENTRO', abertura: '11:00', fechamento: '20:00', ab_h: 11, fech_h: 20 },
        'ASH': { nome: 'ASH - CK SHOPPING ARICANDUVA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AUG': { nome: 'RUA AUGUSTA', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'AVD': { nome: 'AVD - CK AVENIDA DOS ESTADOS', abertura: '11:00', fechamento: '21:00', ab_h: 11, fech_h: 21 },
        'AVE': { nome: 'AVE - CK AVENIDA BRASIL', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AVO': { nome: 'AVO - CK AVENIDA ORATÓRIO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AVT': { nome: 'AVT - CK AVENIDA TIRADENTES', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'AY2': { nome: 'AY2 - CK AYRTON SENNA 2', abertura: '12:00', fechamento: '18:00', ab_h: 12, fech_h: 18 },
        'BAR': { nome: 'BARÃO DE ITAPETININGA', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'BBD': { nome: 'BBD - CK BARUERI CENTRO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BCG': { nome: 'BCG - CK BAURU SHOPPING Q01', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BCZ': { nome: 'BCZ - CK BARBACENA CENTRO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BEL': { nome: 'BELÉM CENTRO', abertura: '12:00', fechamento: '19:00', ab_h: 12, fech_h: 19 },
        'BFC': { nome: 'BFC - CK BOTAFOGO PRAIA SHOPPING', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BFR': { nome: 'BFR - CK BOTAFOGO REAL GRANDEZA', abertura: '10:00', fechamento: '22:00', ab_h: 10, fech_h: 22 },
        'BIC': { nome: 'BARRACÃO BICALHO', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'BLA': { nome: 'BLA - CK BELLAGIO', abertura: '11:00', fechamento: '17:00', ab_h: 11, fech_h: 17 },
        'BLE': { nome: 'BLE - CK BARRACÃO LESTE', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BMA': { nome: 'BMA - CK BARRA MANSA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BMR': { nome: 'BMR - CK BARRA SHOPPING Q01', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BND': { nome: 'BND - CK BANDEIRANTES SHOPPING', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BNM': { nome: 'BNM - CK BONFIM', abertura: '12:00', fechamento: '19:00', ab_h: 12, fech_h: 19 },
        'BR2': { nome: 'BR2 - CK BRÁS 2', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'BRA': { nome: 'BRÁS CENTRO', abertura: '10:00', fechamento: '19:00', ab_h: 10, fech_h: 19 },
        'BRD': { nome: 'BRD - CK BRAGANÇA PAULISTA', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BRE': { nome: 'BRE - CK BRASÍLIA SHOPPING', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BRT': { nome: 'BRT - CK BARRETOS', abertura: '12:00', fechamento: '20:00', ab_h: 12, fech_h: 20 },
        'BS3': { nome: 'BS3 - CK BOTAFOGO SHOPPING 3', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BS4': { nome: 'BS4 - CK BARRACÃO SHOPPING 4', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BSH': { nome: 'BSH - CK BOTAFOGO SHOPPING', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BSP': { nome: 'BSP - CK BRASÍLIA PATIO', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'BUT': { nome: 'BUT - CK BUTANTÃ SHOPPING', abertura: '10:00', fechamento: '21:00', ab_h: 10, fech_h: 21 },
        'DEFAULT': { nome: 'Unidade Padrão', abertura: '08:00', fechamento: '22:00', ab_h: 8, fech_h: 22 }
    };

    let chartHourlyPeak = null;
    let chartPeriodDist = null;
    let chartCategoryDist = null;
    let chartEvasaoHourly = null;
    let chartEvasaoDaily = null;

    let imgDataLayout = null;
    let imgDataLink = null;
    let currentDatasetObj = null;

    window.onload = function() {
        initDb();
        setupDragAndDrop();
        setupImageUploaders();
        updateSelectMenu();
        
        const datasets = getDatasets();
        if (datasets.length > 0) {
            const lastId = datasets[datasets.length - 1].id;
            document.getElementById('dataset-select').value = lastId;
            loadDataset(lastId);
        } else {
            showEmptyState();
        }
    };

    function recalcularComPremissas() {
        if (currentDatasetObj) {
            processAndRenderReport(currentDatasetObj);
        }
    }

    function initDb() {
        if (!localStorage.getItem('forte_datasets')) {
            try { localStorage.setItem('forte_datasets', JSON.stringify([])); } catch(e) {}
        }
    }

    function getDatasets() {
        try { return JSON.parse(localStorage.getItem('forte_datasets')) || []; } catch(e) { return []; }
    }

    function setupDragAndDrop() {
        const dropZone = document.getElementById('drop-zone');
        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            dropZone.addEventListener(eventName, preventDefaults, false);
            document.body.addEventListener(eventName, preventDefaults, false);
        });

        ['dragenter', 'dragover'].forEach(eventName => dropZone.addEventListener(eventName, () => dropZone.classList.add('drag-over'), false));
        ['dragleave', 'drop'].forEach(eventName => dropZone.addEventListener(eventName, () => dropZone.classList.remove('drag-over'), false));

        dropZone.addEventListener('drop', (e) => {
            const dt = e.dataTransfer;
            const files = dt.files;
            if (files && files.length > 0) processMultipleFiles(files);
        }, false);
    }

    function preventDefaults(e) { e.preventDefault(); e.stopPropagation(); }

    function handleFileSelect(event) {
        const files = event.target.files;
        if (files && files.length > 0) processMultipleFiles(files);
        event.target.value = '';
    }

    async function processMultipleFiles(files) {
        document.getElementById('rep-subtitle').innerText = `Processando ${files.length} arquivo(s)... Aguarde.`;
        
        let allData = [];
        let promises = [];
        let fileNames = [];

        for (let i = 0; i < files.length; i++) {
            fileNames.push(files[i].name);
            promises.push(parseFileToPromise(files[i]));
        }

        try {
            const results = await Promise.all(promises);
            
            results.forEach(dataArray => {
                if (dataArray && dataArray.length > 0) {
                    allData = allData.concat(dataArray);
                }
            });

            if (allData.length > 0) {
                let combinedName = fileNames.length === 1 ? fileNames[0] : `${fileNames.length} arquivos consolidados`;
                saveAndLoadNewDataset(combinedName, allData);
            } else {
                alert("Nenhum dado válido encontrado nos arquivos selecionados.");
                showEmptyState();
            }
        } catch (err) {
            alert("Erro ao processar os arquivos: " + err.message);
            showEmptyState();
        }
    }

    function parseFileToPromise(file) {
        return new Promise(async (resolve, reject) => {
            const fileName = file.name;
            const lowerName = fileName.toLowerCase();

            if (lowerName.endsWith('.csv')) {
                Papa.parse(file, {
                    header: true, skipEmptyLines: true, dynamicTyping: true,
                    delimitersToGuess: [';', ',', '\t', '|'],
                    transformHeader: h => h ? h.trim() : h,
                    complete: function(results) { resolve(results.data || []); },
                    error: function(err) { reject(new Error(`Erro CSV (${fileName}): ` + err.message)); }
                });
            } else if (lowerName.endsWith('.xlsx') || lowerName.endsWith('.xls')) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    try {
                        const data = new Uint8Array(e.target.result);
                        const workbook = XLSX.read(data, { type: 'array' });
                        const firstSheetName = workbook.SheetNames[0];
                        const jsonData = XLSX.utils.sheet_to_json(workbook.Sheets[firstSheetName]);
                        resolve(jsonData || []);
                    } catch(err) { reject(new Error(`Erro Excel (${fileName}): ` + err.message)); }
                };
                reader.onerror = () => reject(new Error(`Erro de leitura: ${fileName}`));
                reader.readAsArrayBuffer(file);
            } else if (lowerName.endsWith('.pdf')) {
                try {
                    const extractedRows = await extractDataFromPDF(file);
                    resolve(extractedRows);
                } catch(err) { reject(err); }
            } else {
                reject(new Error(`Formato não suportado: ${fileName}`));
            }
        });
    }

    async function extractDataFromPDF(file) {
        if (typeof pdfjsLib === 'undefined') throw new Error("A biblioteca PDF.js não carregou.");
        const arrayBuffer = await file.arrayBuffer();
        const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
        const textLines = [];

        for (let i = 1; i <= pdf.numPages; i++) {
            const page = await pdf.getPage(i);
            const textContent = await page.getTextContent();
            let lastY = null, currentLine = "";

            for (let item of textContent.items) {
                if (lastY === null || Math.abs(item.transform[5] - lastY) > 4) {
                    if (currentLine.trim()) textLines.push(currentLine.trim());
                    currentLine = item.str; lastY = item.transform[5];
                } else { currentLine += " " + item.str; }
            }
            if (currentLine.trim()) textLines.push(currentLine.trim());
        }

        const extractedRows = [];
        const dateRegex = /(\d{2}\/\d{2}\/\d{4}\s+\d{2}:\d{2}(?::\d{2})?)/;

        textLines.forEach(line => {
            if (line.includes('Página') || line.includes('GUARD BRASIL') || line.includes('Relatório de Ocorrências')) return;
            const dateMatch = line.match(dateRegex);
            if (dateMatch) {
                const horario = dateMatch[1];
                if (line.includes('Ocorrência gerada') || line.includes('Ocorrência finalizada')) return;
                let cleanLine = line.replace(dateMatch[0], '').trim();
                cleanLine = cleanLine.replace(/^Evento\s*\|?/i, '').replace(/^Ação\s*\|?/i, '').trim();
                if (cleanLine.startsWith('TESTE') || cleanLine.length < 4) return;

                let camText = cleanLine.split('|')[0].trim();
                extractedRows.push({
                    'Nome da câmera': camText,
                    'Horário': horario,
                    'Ocorrência': camText,
                    'Checado por': 'Sistema',
                    'ID': String(Math.floor(Math.random() * 90000) + 10000)
                });
            }
        });

        return extractedRows;
    }

    function setupImageUploaders() {
        ['layout', 'link'].forEach(type => {
            const zone = document.getElementById(`upload-zone-${type}`);
            const input = document.getElementById(`file-input-${type}`);

            if (!zone || !input) return;

            zone.addEventListener('click', () => input.click());

            input.addEventListener('change', (e) => {
                if (e.target.files && e.target.files[0]) {
                    processImageFile(e.target.files[0], type);
                }
            });

            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(evt => {
                zone.addEventListener(evt, preventDefaults, false);
            });

            zone.addEventListener('dragover', () => zone.classList.add('drag-over'), false);
            zone.addEventListener('dragleave', () => zone.classList.remove('drag-over'), false);
            zone.addEventListener('drop', (e) => {
                zone.classList.remove('drag-over');
                if (e.dataTransfer.files && e.dataTransfer.files[0]) {
                    processImageFile(e.dataTransfer.files[0], type);
                }
            }, false);

            zone.addEventListener('paste', (e) => {
                const items = (e.clipboardData || e.originalEvent.clipboardData).items;
                for (let item of items) {
                    if (item.type.indexOf('image') !== -1) {
                        const blob = item.getAsFile();
                        processImageFile(blob, type);
                        e.stopPropagation();
                        break;
                    }
                }
            });
        });

        document.addEventListener('paste', (e) => {
            const items = (e.clipboardData || e.originalEvent.clipboardData).items;
            for (let item of items) {
                if (item.type.indexOf('image') !== -1) {
                    const blob = item.getAsFile();
                    if (!imgDataLayout) {
                        processImageFile(blob, 'layout');
                    } else if (!imgDataLink) {
                        processImageFile(blob, 'link');
                    }
                    break;
                }
            }
        });
    }

    function processImageFile(file, type) {
        if (!file || !file.type.startsWith('image/')) {
            alert("Por favor selecione um arquivo de imagem válido.");
            return;
        }

        const reader = new FileReader();
        reader.onload = function(e) {
            const dataUrl = e.target.result;
            const previewImg = document.getElementById(`preview-${type}`);
            const placeholder = document.getElementById(`placeholder-${type}`);
            const actions = document.getElementById(`actions-${type}`);
            const zone = document.getElementById(`upload-zone-${type}`);

            previewImg.src = dataUrl;
            previewImg.style.display = 'block';
            placeholder.style.display = 'none';
            actions.style.display = 'block';
            zone.classList.remove('missing-alert');

            if (type === 'layout') imgDataLayout = dataUrl;
            if (type === 'link') imgDataLink = dataUrl;
        };
        reader.readAsDataURL(file);
    }

    function updateSelectMenu() {
        const select = document.getElementById('dataset-select');
        select.innerHTML = '';
        const datasets = getDatasets();

        if (datasets.length === 0) {
            const opt = document.createElement('option');
            opt.value = '';
            opt.textContent = '-- Nenhum relatório salvo --';
            select.appendChild(opt);
            return;
        }

        datasets.forEach(d => {
            const opt = document.createElement('option');
            opt.value = d.id;
            opt.textContent = d.name;
            select.appendChild(opt);
        });
    }

    function showEmptyState() {
        currentDatasetObj = null;
        document.getElementById('rep-subtitle').innerText = 'Aguardando importação de dados...';
        document.getElementById('kpi-total').innerText = '0';
        document.getElementById('kpi-peak-hour').innerText = '-';
        document.getElementById('kpi-peak-period').innerText = '-';
        document.getElementById('kpi-cameras').innerText = '0';

        document.getElementById('occurrence-sections').innerHTML = `
            <div style="text-align:center; padding: 30px; background-color: #f8fafc; border-radius: 8px; border: 1px dashed #cbd5e1; margin: 20px 0;">
                <p style="margin:0; font-size: 1rem; color: #64748b; font-weight: bold;">Nenhum arquivo de dados carregado.</p>
                <p style="margin:5px 0 0 0; font-size: 0.88rem; color: #94a3b8;">Faça o upload ou arraste arquivos em CSV, Excel ou PDF na caixa acima para gerar a análise.</p>
            </div>
        `;

        document.getElementById('recommendations-box').innerHTML = '<p style="color:#64748b; font-style: italic;">Faça o upload de dados para gerar recomendações automáticas.</p>';
        document.getElementById('commercial-impact-section').innerHTML = '';
        document.querySelector('#audit-table tbody').innerHTML = '<tr><td colspan="5" style="text-align:center; color:#94a3b8; padding:15px;">Nenhum log importado no momento.</td></tr>';

        const riskBanner = document.getElementById('risk-banner');
        riskBanner.className = 'risk-banner risk-estavel';
        document.getElementById('risk-status-text').innerText = 'AGUARDANDO DADOS';
        document.getElementById('risk-score-detail').innerText = 'Score de Risco: -';
        
        const chartsSection = document.querySelector('.charts-section');
        if (chartsSection) chartsSection.style.display = 'block';

        if (chartHourlyPeak) chartHourlyPeak.destroy();
        if (chartPeriodDist) chartPeriodDist.destroy();
        if (chartCategoryDist) chartCategoryDist.destroy();
        if (chartEvasaoHourly) chartEvasaoHourly.destroy();
        if (chartEvasaoDaily) chartEvasaoDaily.destroy();
    }

    function clearDatabase() {
        if (confirm("Deseja apagar todos os relatórios do histórico local?")) {
            try { localStorage.setItem('forte_datasets', JSON.stringify([])); } catch(e) {}
            updateSelectMenu();
            showEmptyState();
        }
    }

    function saveAndLoadNewDataset(filename, rawData) {
        const newDs = { id: 'ds-' + Date.now(), name: `${filename} (${new Date().toLocaleDateString()})`, data: rawData };
        const list = getDatasets(); list.push(newDs);
        try { localStorage.setItem('forte_datasets', JSON.stringify(list)); } catch(e) {}
        updateSelectMenu();
        const select = document.getElementById('dataset-select');
        if (select) select.value = newDs.id;
        processAndRenderReport(newDs);
    }

    function loadDataset(id) {
        if (!id) { showEmptyState(); return; }
        const ds = getDatasets().find(d => d.id === id);
        if (!ds) { showEmptyState(); return; }
        processAndRenderReport(ds);
    }

    function normalizeHeaderString(str) {
        if (!str) return '';
        let s = String(str).trim().toLowerCase();
        s = s.replace(/ã¢|â¢|â¢|ã¢/g, 'â')
             .replace(/ãª|âª|âª|ãª/g, 'ê')
             .replace(/ã¡|â¡|â¡|ã¡/g, 'á')
             .replace(/ã§|â§|â§|ã§/g, 'ç')
             .replace(/ã£|â£|â£|ã£/g, 'ã')
             .replace(/ã©|â©|â©|ã©/g, 'é')
             .replace(/ã³|â³|â³|ã³/g, 'ó');
        return s;
    }

    function getFieldValue(row, possibleNames) {
        if (!row) return '';

        const cleanTargets = possibleNames.map(n => normalizeHeaderString(n));

        for (let i = 0; i < possibleNames.length; i++) {
            const target = cleanTargets[i];
            for (let key in row) {
                if (!key) continue;
                const kNorm = normalizeHeaderString(key);
                if (kNorm === target) {
                    return row[key];
                }
            }
        }

        for (let target of cleanTargets) {
            if (target.includes('nome') && (target.includes('camera') || target.includes('câmera'))) {
                for (let key in row) {
                    if (!key) continue;
                    const kNorm = normalizeHeaderString(key);
                    if (kNorm.includes('nome') && (kNorm.includes('camera') || kNorm.includes('câmera'))) {
                        return row[key];
                    }
                }
            }
        }

        for (let target of cleanTargets) {
            for (let key in row) {
                if (!key) continue;
                const kNorm = normalizeHeaderString(key);

                if (target.includes('câmera') || target.includes('camera')) {
                    if (kNorm.startsWith('id ') || kNorm.includes('endereço') || kNorm.includes('endereco')) {
                        continue;
                    }
                }

                if (kNorm.includes(target) || target.includes(kNorm)) {
                    return row[key];
                }
            }
        }

        return '';
    }

    function parseDate(str) {
        if (!str) return null;
        const cleanStr = String(str).trim();
        const parts = cleanStr.split(' ');
        if (parts.length >= 2) {
            const d = parts[0].split('/'); const t = parts[1].split(':');
            if (d.length === 3 && t.length >= 2) return new Date(d[2], d[1] - 1, d[0], t[0], t[1], t[2] || 0);
        }
        const parsed = new Date(cleanStr);
        return isNaN(parsed.getTime()) ? null : parsed;
    }

    function checarHorarioOperacional(siglaUnidade, dataHora) {
        if (!dataHora || isNaN(dataHora.getTime())) return { emOperacao: true, texto: 'Horário Indefinido' };
        
        const config = GLOSSARIO_HORARIOS_UNIDADES[siglaUnidade] || GLOSSARIO_HORARIOS_UNIDADES['DEFAULT'];
        const hour = dataHora.getHours();
        const emOperacao = (hour >= config.ab_h && hour < config.fech_h);

        return {
            emOperacao: emOperacao,
            texto: emOperacao ? `Expediente (${config.abertura} às ${config.fechamento})` : `FORA DE EXPEDIENTE (${config.abertura} às ${config.fechamento})`,
            abertura: config.abertura,
            fechamento: config.fechamento,
            nomeUnidade: config.nome
        };
    }

    function mapOcorrencia(codeFromCam, rawOcorrenciaText) {
        if (codeFromCam) {
            const cleanCode = String(codeFromCam).trim().padStart(2, '0');
            if (MAP_OCORRENCIAS[cleanCode]) return MAP_OCORRENCIAS[cleanCode];
        }

        if (rawOcorrenciaText) {
            const txt = String(rawOcorrenciaText).toUpperCase();
            if (txt.includes('EPI')) {
                if (txt.includes('DETECÇÃO') || txt.includes('COM EPI')) return MAP_OCORRENCIAS['13'];
                return MAP_OCORRENCIAS['01'];
            }
            if (txt.includes('AGLOMERAÇÃO') || txt.includes('AGLOMERACAO')) {
                if (txt.includes('DELIVERY')) return MAP_OCORRENCIAS['03'];
                return MAP_OCORRENCIAS['02'];
            }
            if (txt.includes('EVASÃO') || txt.includes('EVASAO')) {
                if (txt.includes('BALCÃO') || txt.includes('BALCAO')) return MAP_OCORRENCIAS['05'];
                if (txt.includes('COLD')) return MAP_OCORRENCIAS['06'];
                return MAP_OCORRENCIAS['04'];
            }
            if (txt.includes('CONGESTIONAMENTO') || txt.includes('FILA')) return MAP_OCORRENCIAS['07'];
            if (txt.includes('INATIVIDADE')) return MAP_OCORRENCIAS['08'];
            if (txt.includes('ANIMAL')) return MAP_OCORRENCIAS['09'];
            if (txt.includes('INTRUSÃO') || txt.includes('INTRUSAO')) return MAP_OCORRENCIAS['10'];
            if (txt.includes('PERMANÊNCIA') || txt.includes('PERMANENCIA')) return MAP_OCORRENCIAS['11'];
            if (txt.includes('MUDANÇA') || txt.includes('CENA')) return MAP_OCORRENCIAS['12'];
            if (txt.includes('VEÍCULO') || txt.includes('VEICULO')) {
                if (txt.includes('AUSÊNCIA') || txt.includes('SEM')) return MAP_OCORRENCIAS['14'];
                return MAP_OCORRENCIAS['15'];
            }
        }
        return 'AGLOMERAÇÃO DE CLIENTES';
    }

    function agruparJanelas(eventos) {
        if (!eventos || eventos.length === 0) return [];
        eventos.sort((a, b) => a.dataHora - b.dataHora);

        let windows = [];
        let currentWindow = {
            inicio: eventos[0].dataHora,
            fim: eventos[0].dataHora,
            duracaoTotal: eventos[0].duracaoMin
        };

        const TOLERANCE_MS = 15 * 60 * 1000;

        for (let i = 1; i < eventos.length; i++) {
            const ev = eventos[i];
            const diff = ev.dataHora - currentWindow.fim;

            if (diff <= TOLERANCE_MS) {
                currentWindow.fim = ev.dataHora;
                currentWindow.duracaoTotal += ev.duracaoMin;
            } else {
                windows.push(currentWindow);
                currentWindow = {
                    inicio: ev.dataHora,
                    fim: ev.dataHora,
                    duracaoTotal: ev.duracaoMin
                };
            }
        }
        windows.push(currentWindow);
        return windows;
    }

    function formatTime(date) {
        return `${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`;
    }

    function formatD(d) {
        if (!d) return '--/--/----';
        return `${String(d.getDate()).padStart(2, '0')}/${String(d.getMonth() + 1).padStart(2, '0')}/${d.getFullYear()}`;
    }

    function formatBRL(val) {
        return val.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function formatNumPT(val, decimals = 1) {
        return val.toLocaleString('pt-BR', { minimumFractionDigits: decimals, maximumFractionDigits: decimals });
    }

    function processAndRenderReport(dataset) {
        currentDatasetObj = dataset;
        const rows = dataset.data;
        if (!rows || rows.length === 0) { showEmptyState(); return; }

        let total = rows.length;
        let minDate = null, maxDate = null;
        let unidadeGeral = 'Geral';

        const hourlyCounts = Array(24).fill(0);
        const periodCounts = { 'Madrugada (00h-06h)': 0, 'Manhã (06h-12h)': 0, 'Tarde (12h-18h)': 0, 'Noite (18h-23h)': 0 };
        const cameraSet = new Set();
        const occurrenceMap = {};

        rows.forEach(r => {
            const rawHorario = getFieldValue(r, ['Horário', 'Horario', 'Data', 'Date', 'Data/Hora', 'Time', 'Timestamp']);
            const h1 = parseDate(rawHorario);

            if (h1 && !isNaN(h1.getTime())) {
                if (!minDate || h1 < minDate) minDate = h1;
                if (!maxDate || h1 > maxDate) maxDate = h1;

                const hour = h1.getHours();
                hourlyCounts[hour]++;

                if (hour >= 0 && hour < 6) periodCounts['Madrugada (00h-06h)']++;
                else if (hour >= 6 && hour < 12) periodCounts['Manhã (06h-12h)']++;
                else if (hour >= 12 && hour < 18) periodCounts['Tarde (12h-18h)']++;
                else periodCounts['Noite (18h-23h)']++;
            }

            const rawCamera = getFieldValue(r, ['Nome da câmera', 'Nome da camera', 'Câmera', 'Camera', 'Posto', 'Equipamento', 'Local', 'Câmera/Posto']);
            let codeFromCam = '';
            let lineUnit = '';

            if (rawCamera) {
                const camStr = String(rawCamera).trim();
                cameraSet.add(camStr);

                const parts = camStr.split('-').map(p => p.trim());
                
                if (parts.length >= 2) {
                    const p0 = parts[0].toUpperCase();
                    const p1 = parts[1].toUpperCase();

                    if (GLOSSARIO_HORARIOS_UNIDADES[p0] && p0 !== 'DEFAULT') {
                        lineUnit = p0;
                        codeFromCam = parts[1];
                    } else {
                        lineUnit = p1;
                        if (parts.length >= 3) {
                            codeFromCam = parts[2];
                        }
                    }
                } else {
                    for (let tok of (camStr.match(/\b[A-Za-z0-9]{2,4}\b/g) || [])) {
                        const tokU = tok.toUpperCase();
                        if (GLOSSARIO_HORARIOS_UNIDADES[tokU] && tokU !== 'DEFAULT') {
                            lineUnit = tokU;
                            break;
                        }
                    }
                    if (!lineUnit) {
                        const m = camStr.match(/\b([A-Za-z0-9]{2,4})\b/);
                        if (m) lineUnit = m[1].toUpperCase();
                    }
                }

                if (lineUnit) {
                    r._unitCode = lineUnit;
                    if (unidadeGeral === 'Geral') {
                        unidadeGeral = lineUnit;
                    }
                }
            }

            const rawOcorrencia = getFieldValue(r, ['Ocorrência', 'Ocorrencia', 'Evento', 'Tipo', 'Alerta']);
            const ocorrenciaMapeada = mapOcorrencia(codeFromCam, rawOcorrencia);
            
            const siglaUso = r._unitCode || unidadeGeral;
            const statusOp = checarHorarioOperacional(siglaUso, h1);

            r._normCamera = rawCamera;
            r._normHorario = rawHorario;
            r._normOcorrencia = ocorrenciaMapeada;
            r._normStatusOp = statusOp;
            r._normChecadoPor = getFieldValue(r, ['Checado por', 'Checado Por', 'Operador', 'Responsável', 'Validador']) || 'Sistema';
            r._normId = getFieldValue(r, ['ID', 'Id', 'Código']);
            if (!r._normId || r._normId === '121') {
                r._normId = getFieldValue(r, ['ID']);
            }

            r._duracaoMin = parseFloat(getFieldValue(r, ['Duração', 'Duracao', 'Tempo', 'Permanência', 'Minutos'])) || 7;

            const tipo = r._normOcorrencia;
            if (!occurrenceMap[tipo]) {
                occurrenceMap[tipo] = {
                    total: 0,
                    hours: Array(24).fill(0),
                    periods: { Madrugada:0, Manhã:0, Tarde:0, Noite:0 },
                    evasaoHorariosExatos: [],
                    evasaoTempoTotalMinutos: 0,
                    evasaoEmExpedienteCount: 0,
                    evasaoCanais: {},
                    evasaoDias: {},
                    evasaoEventos: []
                };
            }
            occurrenceMap[tipo].total++;

            if (h1 && !isNaN(h1.getTime())) {
                const hour = h1.getHours();
                occurrenceMap[tipo].hours[hour]++;

                if (hour >= 0 && hour < 6) occurrenceMap[tipo].periods.Madrugada++;
                else if (hour >= 6 && hour < 12) occurrenceMap[tipo].periods.Manhã++;
                else if (hour >= 12 && hour < 18) occurrenceMap[tipo].periods.Tarde++;
                else occurrenceMap[tipo].periods.Noite++;

                const isEvasao = tipo.toUpperCase().includes('EVASÃO') || tipo.toUpperCase().includes('EVASAO');
                if (isEvasao && statusOp.emOperacao) {
                    const timeOnly = `${String(h1.getHours()).padStart(2, '0')}:${String(h1.getMinutes()).padStart(2, '0')}`;
                    occurrenceMap[tipo].evasaoHorariosExatos.push(timeOnly);
                    occurrenceMap[tipo].evasaoTempoTotalMinutos += r._duracaoMin;
                    occurrenceMap[tipo].evasaoEmExpedienteCount++;

                    const yyyy = h1.getFullYear();
                    const mm = String(h1.getMonth() + 1).padStart(2, '0');
                    const dd = String(h1.getDate()).padStart(2, '0');
                    const dateKey = `${yyyy}-${mm}-${dd}`;
                    if (!occurrenceMap[tipo].evasaoDias[dateKey]) {
                        occurrenceMap[tipo].evasaoDias[dateKey] = 0;
                    }
                    occurrenceMap[tipo].evasaoDias[dateKey] += r._duracaoMin;

                    let chName = rawCamera ? String(rawCamera).trim() : 'Canal Geral';
                    if (chName.includes('-')) {
                        const parts = chName.split('-').map(p => p.trim());
                        if (parts.length >= 4) {
                            chName = parts[3];
                        } else if (parts.length > 1 && parts[parts.length - 1].toUpperCase().includes('CANAL')) {
                            chName = parts[parts.length - 1];
                        }
                    }

                    if (!occurrenceMap[tipo].evasaoCanais[chName]) {
                        occurrenceMap[tipo].evasaoCanais[chName] = { count: 0, tempoMin: 0 };
                    }
                    occurrenceMap[tipo].evasaoCanais[chName].count++;
                    occurrenceMap[tipo].evasaoCanais[chName].tempoMin += r._duracaoMin;

                    occurrenceMap[tipo].evasaoEventos.push({
                        dataHora: h1,
                        canal: chName,
                        duracaoMin: r._duracaoMin
                    });
                }
            }
        });

        let periodoTexto = '';
        if (minDate && maxDate) {
            const dtInicial = formatD(minDate);
            const dtFinal = formatD(maxDate);

            const getWeekOfYear = (d) => {
                const date = new Date(d.getTime());
                date.setHours(0, 0, 0, 0);
                date.setDate(date.getDate() + 3 - (date.getDay() + 6) % 7);
                const week1 = new Date(date.getFullYear(), 0, 4);
                const week = 1 + Math.round(((date.getTime() - week1.getTime()) / 86400000 - 3 + (week1.getDay() + 6) % 7) / 7);
                return `${week}ª Semana do Ano`;
            };

            const semanaInicial = getWeekOfYear(minDate);
            const semanaFinal = getWeekOfYear(maxDate);

            const semanaTexto = (semanaInicial === semanaFinal) 
                ? ` (${semanaInicial})` 
                : ` (${semanaInicial} à ${semanaFinal})`;

            if (dtInicial === dtFinal) {
                periodoTexto = ` | Data: ${dtInicial}${semanaTexto}`;
            } else {
                periodoTexto = ` | Período: ${dtInicial} à ${dtFinal}${semanaTexto}`;
            }
        }

        const subtitleEl = document.getElementById('rep-subtitle');
        subtitleEl.innerText = `Unidade: ${unidadeGeral}${periodoTexto}`;

        const overallPeakHour = hourlyCounts.indexOf(Math.max(...hourlyCounts));
        const maxEvAtPeak = hourlyCounts[overallPeakHour];
        
        let peakPeriod = 'Noite', maxPVal = 0;
        for (const [pName, pVal] of Object.entries(periodCounts)) {
            if (pVal > maxPVal) { maxPVal = pVal; peakPeriod = pName.split(' ')[0]; }
        }

        document.getElementById('kpi-total').innerText = total;
        document.getElementById('kpi-peak-hour').innerText = maxEvAtPeak > 0 ? `${overallPeakHour}:00h (${maxEvAtPeak} ev.)` : '-';
        document.getElementById('kpi-peak-period').innerText = maxPVal > 0 ? peakPeriod : '-';
        document.getElementById('kpi-cameras').innerText = cameraSet.size > 0 ? cameraSet.size : '1';

        const riskBanner = document.getElementById('risk-banner');
        if (total > 30) {
            riskBanner.className = 'risk-banner risk-critico';
            document.getElementById('risk-status-text').innerText = 'ATENÇÃO CRÍTICA';
            document.getElementById('risk-score-detail').innerText = 'Score de Risco: Alto Volume de Ocorrências';
        } else if (total > 10) {
            riskBanner.className = 'risk-banner risk-alerta';
            document.getElementById('risk-status-text').innerText = 'ALERTA OPERACIONAL';
            document.getElementById('risk-score-detail').innerText = 'Score de Risco: Médio';
        } else {
            riskBanner.className = 'risk-banner risk-estavel';
            document.getElementById('risk-status-text').innerText = 'OPERAÇÃO ESTÁVEL';
            document.getElementById('risk-score-detail').innerText = 'Score de Risco: Baixo';
        }

        renderOccurrenceSections(occurrenceMap, unidadeGeral, minDate, maxDate);
        renderRecommendations(occurrenceMap);
        renderCommercialImpactSection(occurrenceMap, unidadeGeral);
        renderAuditTable(rows);
        renderHourlyPeakCharts(hourlyCounts, periodCounts, occurrenceMap, unidadeGeral);
    }

    function renderCommercialImpactSection(occurrenceMap, unidade) {
        const container = document.getElementById('commercial-impact-section');
        if (!container) return;

        // Consolida os minutos de evasão em expediente por dia
        const diasConsolidados = {};
        let totalMinutosEvasao = 0;

        for (const [tipo, data] of Object.entries(occurrenceMap)) {
            const isEvasao = tipo.toUpperCase().includes('EVASÃO') || tipo.toUpperCase().includes('EVASAO');
            if (isEvasao && data.evasaoDias) {
                for (const [dateKey, mins] of Object.entries(data.evasaoDias)) {
                    if (!diasConsolidados[dateKey]) diasConsolidados[dateKey] = 0;
                    diasConsolidados[dateKey] += mins;
                    totalMinutosEvasao += mins;
                }
            }
        }

        const sortedDates = Object.keys(diasConsolidados).sort();
        if (sortedDates.length === 0 || totalMinutosEvasao <= 0) {
            container.innerHTML = '';
            return;
        }

        const gcMedio = parseFloat(document.getElementById('input-gc-medio')?.value) || 14;
        const tmMedio = parseFloat(document.getElementById('input-tm-medio')?.value) || 11;

        const horasTotais = totalMinutosEvasao / 60;
        const gcTotalExposto = horasTotais * gcMedio;
        const vendaTotalExposta = gcTotalExposto * tmMedio;
        const tempoTotalStr = formatarMinutosParaHoras(totalMinutosEvasao);

        // Identifica o dia de maior exposição
        let maxDateKey = sortedDates[0];
        let maxMins = diasConsolidados[maxDateKey];
        sortedDates.forEach(dk => {
            if (diasConsolidados[dk] > maxMins) {
                maxMins = diasConsolidados[dk];
                maxDateKey = dk;
            }
        });

        const pctDiaPico = ((maxMins / totalMinutosEvasao) * 100).toFixed(1);
        const mediaDiariaVenda = vendaTotalExposta / sortedDates.length;

        let maxDiaLabel = '';
        let tableRowsHtml = '';

        sortedDates.forEach(dateKey => {
            const mins = diasConsolidados[dateKey];
            const hrs = mins / 60;
            const gcDia = hrs * gcMedio;
            const vendaDia = gcDia * tmMedio;

            const parts = dateKey.split('-');
            const dObj = new Date(parts[0], parts[1] - 1, parts[2]);
            const diaStr = `${parts[2]}/${parts[1]}`;
            const dow = ['Dom', 'Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb'][dObj.getDay()];
            const dataFmt = `${diaStr} (${dow})`;

            const isPeak = (dateKey === maxDateKey);
            if (isPeak) maxDiaLabel = diaStr;

            tableRowsHtml += `
                <tr class="${isPeak ? 'row-peak' : ''}">
                    <td>${dataFmt}</td>
                    <td>${formatarMinutosParaHoras(mins)}</td>
                    <td>${formatNumPT(gcDia, 1)}</td>
                    <td>${formatBRL(vendaDia)}</td>
                </tr>
            `;
        });

        container.innerHTML = `
            <div class="impacto-wrapper">
                <div class="impacto-banner">
                    <span>IMPACTO COMERCIAL POTENCIAL - CASE KIOSK</span>
                    <span>${unidade}</span>
                </div>

                <div class="impacto-premissas">
                    Premissas: GC médio = ${gcMedio}/h | TM = ${formatBRL(tmMedio)} | Ausência acumulada = ${tempoTotalStr}
                </div>

                <div class="impacto-kpis">
                    <div class="impacto-kpi-card">
                        <label>TEMPO DE AUSÊNCIA</label>
                        <div class="val">${tempoTotalStr}</div>
                    </div>
                    <div class="impacto-kpi-card">
                        <label>GC POTENCIAL EXPOSTO</label>
                        <div class="val">${Math.round(gcTotalExposto)}</div>
                    </div>
                    <div class="impacto-kpi-card">
                        <label>VENDA POTENCIAL EXPOSTA</label>
                        <div class="val">${formatBRL(vendaTotalExposta)}</div>
                    </div>
                </div>

                <div class="impacto-grid">
                    <div class="impacto-table-card">
                        <div>
                            <div class="impacto-table-title">IMPACTO POTENCIAL POR DIA</div>
                            <table class="impacto-table">
                                <thead>
                                    <tr>
                                        <th width="28%">DATA</th>
                                        <th width="22%">AUSÊNCIA</th>
                                        <th width="24%">GC EXPOSTO</th>
                                        <th width="26%">VENDA POTENCIAL</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    ${tableRowsHtml}
                                </tbody>
                            </table>
                        </div>
                        <div class="impacto-total-bar">
                            <span>TOTAL DA SEMANA</span>
                            <span>${tempoTotalStr}</span>
                            <span>${Math.round(gcTotalExposto)} GC</span>
                            <span>${formatBRL(vendaTotalExposta)}</span>
                        </div>
                    </div>

                    <div class="impacto-side">
                        <div class="impacto-box-blue">
                            <h4>METODOLOGIA DO CÁLCULO</h4>
                            <ul class="impacto-met-list">
                                <li>1. 1 alerta = 1 janela completa de 7 min sem operador.</li>
                                <li>2. Alertas sucessivos acumulam tempo de ausência.</li>
                                <li>3. GC médio considerado = ${gcMedio} transações por hora.</li>
                                <li>4. TM considerado = ${formatBRL(tmMedio)} por transação.</li>
                                <li>5. Venda potencial = horas ausentes x GC/h x TM.</li>
                            </ul>
                        </div>

                        <div class="impacto-box-yellow">
                            <h4>LEITURA EXECUTIVA</h4>
                            <ul class="impacto-exec-list">
                                <li>• <strong>${maxDiaLabel} concentra ${pctDiaPico}% da exposição semanal.</strong></li>
                                <li>• ${tempoTotalStr} de ausência representam ~${Math.round(gcTotalExposto)} GC expostos.</li>
                                <li>• Venda potencial semanal: ${formatBRL(vendaTotalExposta)}.</li>
                                <li>• Média diária de exposição: ${formatBRL(mediaDiariaVenda)}.</li>
                            </ul>
                        </div>

                        <div class="impacto-box-blue">
                            <h4>PRÓXIMO PASSO</h4>
                            <div class="impacto-next-text">
                                Cruzar IA + Relatório de Inoperância + Venda / GC por faixa horária.
                            </div>
                        </div>
                    </div>
                </div>

                <div class="impacto-nota">
                    <strong>NOTA METODOLÓGICA</strong>
                    <p>
                        Os valores representam uma estimativa de venda potencial exposta à ausência do operador, com base nas premissas de GC e TM informadas. Não equivalem a perda financeira comprovada. A estimativa deve ser refinada pelo cruzamento com o relatório corporativo de inoperância e com vendas/Guest Count por faixa horária.
                    </p>
                </div>
            </div>
        `;
    }

    function renderOccurrenceSections(map, unidade, minDate, maxDate) {
        const container = document.getElementById('occurrence-sections');
        container.innerHTML = '';

        let idx = 1;

        for (const [tipo, data] of Object.entries(map)) {
            const peakHour = data.hours.indexOf(Math.max(...data.hours));
            const maxVal = data.hours[peakHour];
            const peakPct = ((maxVal / data.total) * 100 || 0).toFixed(1);

            let maxPeriod = 'Noite', maxPVal = 0;
            for (const [p, val] of Object.entries(data.periods)) {
                if (val > maxPVal) { maxPVal = val; maxPeriod = p; }
            }

            const isEvasao = tipo.toUpperCase().includes('EVASÃO') || tipo.toUpperCase().includes('EVASAO');

            let evasaoBlock = '';
            if (isEvasao && data.evasaoEventos.length > 0) {
                let canaisMap = {};
                data.evasaoEventos.forEach(ev => {
                    if (!canaisMap[ev.canal]) canaisMap[ev.canal] = { eventos: [], dias: {} };
                    canaisMap[ev.canal].eventos.push(ev);

                    const yyyy = ev.dataHora.getFullYear();
                    const mm = String(ev.dataHora.getMonth() + 1).padStart(2, '0');
                    const dd = String(ev.dataHora.getDate()).padStart(2, '0');
                    const dateKey = `${yyyy}-${mm}-${dd}`;

                    if (!canaisMap[ev.canal].dias[dateKey]) canaisMap[ev.canal].dias[dateKey] = [];
                    canaisMap[ev.canal].dias[dateKey].push(ev);
                });

                for (let [canal, dadosCanal] of Object.entries(canaisMap)) {
                    let totalAlertas = dadosCanal.eventos.length;
                    let tempoTotalMin = dadosCanal.eventos.reduce((acc, ev) => acc + ev.duracaoMin, 0);
                    let tempoTotalStr = formatarMinutosParaHoras(tempoTotalMin);

                    let hourCounts = Array(24).fill(0);
                    dadosCanal.eventos.forEach(ev => { hourCounts[ev.dataHora.getHours()]++; });
                    let ph = hourCounts.indexOf(Math.max(...hourCounts));
                    let mv = hourCounts[ph];
                    let picoStr = `${ph}:00h (${mv} ev.)`;

                    let tableRows = '';
                    let sortedDates = Object.keys(dadosCanal.dias).sort();

                    sortedDates.forEach(dateKey => {
                        let wEvents = dadosCanal.dias[dateKey];
                        let windows = agruparJanelas(wEvents);

                        const parts = dateKey.split('-');
                        const dObj = new Date(parts[0], parts[1]-1, parts[2]);
                        const diaStr = `${parts[2]}/${parts[1]}`;
                        const dow = ['Dom', 'Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb'][dObj.getDay()];
                        const dataFmt = `${diaStr} (${dow})`;

                        let badgesHtml = windows.map(w => {
                            let iStr = formatTime(w.inicio);
                            let fStr = formatTime(w.fim);
                            let lbl = (iStr === fStr) ? iStr : `${iStr} - ${fStr}`;
                            return `<div class="janela-badge"><span style="margin-right:3px;">🕒</span> ${lbl}</div>`;
                        }).join('');

                        let tDiaMin = windows.reduce((acc, w) => acc + w.duracaoTotal, 0);
                        let tDiaStr = formatarMinutosParaHoras(tDiaMin);

                        tableRows += `
                            <tr>
                                <td style="font-weight:bold; color:#1e3a8a; vertical-align:middle;">${dataFmt}</td>
                                <td class="badges-cell">${badgesHtml}</td>
                                <td style="font-weight:bold; text-align:center; vertical-align:middle;">${tDiaStr}</td>
                            </tr>
                        `;
                    });

                    evasaoBlock += `
                        <div class="janelas-wrapper">
                            <div class="janelas-main-title">
                                <div>JANELAS DE ALERTAS DE AUSÊNCIA — CASE KIOSK | ${canal}</div>
                            </div>
                            <div style="font-size:0.72rem; color:#64748b; padding:0 12px 6px 12px; background:white; font-weight:600;">
                                Base: relatório de eventos | Período: ${formatD(minDate)} a ${formatD(maxDate)}
                            </div>
                            <div class="janelas-foco-banner">
                                <div>⚠️ FOCO ANALÍTICO: JANELAS DE ALERTA POR DATA</div>
                                <div>📊 Unidade: ${unidade} | Score: Alto</div>
                            </div>
                            
                            <div class="janelas-cards-container">
                                <div class="janela-kpi">
                                    <div class="janela-kpi-icon">📄</div>
                                    <div class="janela-kpi-data">
                                        <label>TOTAL DE ALERTAS</label>
                                        <span>${totalAlertas}</span>
                                    </div>
                                </div>
                                <div class="janela-kpi">
                                    <div class="janela-kpi-icon">🕒</div>
                                    <div class="janela-kpi-data">
                                        <label>PICO GERAL</label>
                                        <span>${picoStr}</span>
                                    </div>
                                </div>
                                <div class="janela-kpi">
                                    <div class="janela-kpi-icon">📷</div>
                                    <div class="janela-kpi-data">
                                        <label>CANAIS MONITORADOS</label>
                                        <span>1</span>
                                    </div>
                                </div>
                                <div class="janela-kpi">
                                    <div class="janela-kpi-icon">⏳</div>
                                    <div class="janela-kpi-data">
                                        <label>TEMPO INFORMADO NO RELATÓRIO</label>
                                        <span>${tempoTotalStr}</span>
                                    </div>
                                </div>
                            </div>

                            <div class="janelas-body">
                                <div class="janelas-table-section">
                                    <div class="janelas-table-title">📊 JANELAS CONSOLIDADAS DE ALERTA</div>
                                    <table class="janelas-table">
                                        <thead>
                                            <tr>
                                                <th width="22%">DATA (DIA)</th>
                                                <th width="63%">JANELAS DE ALERTA (HH:MM)</th>
                                                <th width="15%" style="text-align:center;">TOTAL DO DIA<br><span style="font-size:0.6rem">(HH:MM)</span></th>
                                            </tr>
                                        </thead>
                                        <tbody>
                                            ${tableRows}
                                        </tbody>
                                    </table>
                                </div>
                                <div class="janelas-side">
                                    <div class="side-box">
                                        <div class="side-box-title">⚙️ CRITÉRIO UTILIZADO</div>
                                        <ul class="criterio-list">
                                            <li class="criterio-item">
                                                <div class="criterio-number">1</div>
                                                <div>Janelas agrupadas por proximidade temporal dos alertas</div>
                                            </li>
                                            <li class="criterio-item">
                                                <div class="criterio-number">2</div>
                                                <div>Base exclusiva nos timestamps do log de eventos</div>
                                            </li>
                                            <li class="criterio-item">
                                                <div class="criterio-number">3</div>
                                                <div>Referência visual; não substitui a duração real da ausência</div>
                                            </li>
                                        </ul>
                                    </div>
                                    <div class="side-box" style="background:#fefce8; border-color:#fde047;">
                                        <div class="side-box-title"><i style="color:#eab308; font-style:normal;">💡</i> LEITURA EXECUTIVA</div>
                                        <div class="leitura-texto">
                                            O maior adensamento de alertas ocorreu às <strong>${ph}h</strong>, com forte recorrência ao longo do período da <strong>${maxPeriod.toLowerCase()}</strong>.<br><br>
                                            Observa-se dispersão de janelas ao longo do dia, indicando possível permanência prolongada de ausência ou múltiplas recorrências no mesmo posto.
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div class="janela-footer">
                                <strong>i</strong> Observação: as janelas acima representam agrupamentos de alertas com base nos horários registrados e não equivalem, isoladamente, ao tempo real de ausência do operador.
                            </div>
                        </div>
                    `;
                }
            }

            const analiseText = !isEvasao ? `
                <p><strong>Resumo:</strong> Total de registros detectados: <strong>${data.total}</strong>.</p>
                <p><strong>Horário de Pico:</strong> ${peakHour}:00h, com ${maxVal} evento(s), representando ${peakPct}% do total da categoria.</p>
                <p><strong>Distribuição por Período:</strong> Madrugada: ${data.periods.Madrugada} | Manhã: ${data.periods.Manhã} | Tarde: ${data.periods.Tarde} | Noite: ${data.periods.Noite}</p>
                <div class="analysis-text">
                    <strong>Análise:</strong> A ocorrência de <em>${tipo}</em> apresenta maior concentração no período da <strong>${maxPeriod}</strong>, com pico acentuado às <strong>${peakHour}:00h</strong>. Recomenda-se atenção preventiva dos supervisores durante estes horários.
                </div>
            ` : '';

            const html = `
                <div class="section-block" style="${isEvasao ? 'border:none;' : ''}">
                    <h2 style="${isEvasao ? 'display:none;' : ''}">${idx}. ${tipo.toUpperCase()}</h2>
                    ${analiseText}
                    ${evasaoBlock}
                </div>
            `;
            container.innerHTML += html;
            idx++;
        }
    }

    function renderRecommendations(map) {
        const box = document.getElementById('recommendations-box');
        let html = '<ul style="padding-left:20px; line-height: 1.4; margin: 4px 0;">';

        for (const [tipo, data] of Object.entries(map)) {
            const peakHour = data.hours.indexOf(Math.max(...data.hours));
            const tLower = tipo.toLowerCase();

            if (tLower.includes('epi')) {
                html += `<li><strong>EPI / Segurança:</strong> Horário crítico às <strong>${peakHour}:00h</strong>. Action: Reforçar fiscalização do uso de EPIs.</li>`;
            } else if (tLower.includes('evasão') || tLower.includes('evasao')) {
                html += `<li><strong>Evasão do Posto:</strong> Ocorrências acumuladas em expediente. Recomenda-se monitoramento ostensivo e verificação do tempo de pausa do operador.</li>`;
            } else if (tLower.includes('aglomeração')) {
                html += `<li><strong>Aglomeração / Atendimento:</strong> Horário crítico às <strong>${peakHour}:00h</strong>. Action: Organizar filas e direcionar equipe de apoio no pico.</li>`;
            } else {
                html += `<li><strong>${tipo}:</strong> Alerta operacional no período de pico (${peakHour}:00h). Monitoramento contínuo ativado.</li>`;
            }
        }
        html += '</ul>';
        box.innerHTML = html;
    }

    function renderAuditTable(rows) {
        const tbody = document.querySelector('#audit-table tbody');
        tbody.innerHTML = '';

        rows.forEach(r => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td>${r._normId || '-'}</td>
                <td>${r._normCamera || '-'}</td>
                <td>${r._normHorario || '-'}</td>
                <td>${r._normOcorrencia || '-'}</td>
                <td>${r._normChecadoPor || '-'}</td>
            `;
            tbody.appendChild(tr);
        });
    }

    function formatarMinutosParaHoras(minutos) {
        if (!minutos || minutos === 0) return '0h00';
        const hrs = Math.floor(minutos / 60);
        const mins = Math.round(minutos % 60);
        const minsStr = String(mins).padStart(2, '0');
        return `${hrs}h${minsStr}`;
    }

    function renderHourlyPeakCharts(hourlyCounts, periodCounts, occurrenceMap, unidade) {
        if (chartHourlyPeak) chartHourlyPeak.destroy();
        if (chartPeriodDist) chartPeriodDist.destroy();
        if (chartCategoryDist) chartCategoryDist.destroy();
        if (chartEvasaoHourly) chartEvasaoHourly.destroy();
        if (chartEvasaoDaily) chartEvasaoDaily.destroy();

        const isOnlyEvasao = Object.keys(occurrenceMap).length > 0 && 
                             Object.keys(occurrenceMap).every(tipo => tipo.toUpperCase().includes('EVASÃO') || tipo.toUpperCase().includes('EVASAO'));
        
        const chartsSection = document.querySelector('.charts-section');
        if (chartsSection) {
            chartsSection.style.display = isOnlyEvasao ? 'none' : 'block';
        }

        const hourLabels = Array.from({length: 24}, (_, i) => `${i}`);
        
        if (!isOnlyEvasao) {
            const ctx1 = document.getElementById('chartHourlyPeak').getContext('2d');
            
            const barColors = [
                '#312e81', '#312e81', '#312e81', '#312e81', '#312e81', '#1e40af', 
                '#0284c7', '#0369a1', '#0f766e', '#0d9488', '#14b8a6', '#10b981', 
                '#22c55e', '#16a34a', '#15803d', '#65a30d', '#84cc16', '#a3e635', 
                '#ea580c', '#d97706', '#b45309', '#7c2d12', '#4c1d95', '#312e81'  
            ];

            chartHourlyPeak = new Chart(ctx1, {
                type: 'bar',
                data: {
                    labels: hourLabels,
                    datasets: [{
                        label: 'Frequência de Ocorrências',
                        data: hourlyCounts,
                        backgroundColor: barColors,
                        borderRadius: 3
                    }]
                },
                options: {
                    responsive: true, maintainAspectRatio: false,
                    plugins: {
                        title: { display: true, text: 'Frequência de Ocorrências por Horário (0h - 23h)', font: { size: 12, weight: 'bold' } },
                        legend: { display: false }
                    },
                    scales: {
                        x: { title: { display: true, text: 'Hora do Dia', font: { size: 9 } }, ticks: { font: { size: 8 } } },
                        y: { title: { display: true, text: 'Qtd Incidentes', font: { size: 9 } }, beginAtZero: true, ticks: { stepSize: 1, font: { size: 8 } } }
                    }
                }
            });

            const ctx2 = document.getElementById('chartPeriodDist').getContext('2d');
            chartPeriodDist = new Chart(ctx2, {
                type: 'doughnut',
                data: {
                    labels: Object.keys(periodCounts),
                    datasets: [{ data: Object.values(periodCounts), backgroundColor: ['#312e81', '#0284c7', '#16a34a', '#d97706'] }]
                },
                options: {
                    responsive: true, maintainAspectRatio: false,
                    plugins: {
                        title: { display: true, text: 'Distribuição por Período', font: { size: 10 } },
                        legend: { position: 'bottom', labels: { boxWidth: 9, font: { size: 8 } } }
                    }
                }
            });

            const ctx3 = document.getElementById('chartCategoryDist').getContext('2d');
            const catLabels = Object.keys(occurrenceMap);
            const catTotals = catLabels.map(k => occurrenceMap[k].total);

            chartCategoryDist = new Chart(ctx3, {
                type: 'bar',
                data: {
                    labels: catLabels,
                    datasets: [{ label: 'Total', data: catTotals, backgroundColor: '#1e40af', borderRadius: 3 }]
                },
                options: {
                    responsive: true, maintainAspectRatio: false,
                    plugins: { title: { display: true, text: 'Ocorrências por Categoria', font: { size: 10 } }, legend: { display: false } },
                    scales: { 
                        x: { ticks: { font: { size: 8 } } },
                        y: { beginAtZero: true, ticks: { stepSize: 1, font: { size: 8 } } } 
                    }
                }
            });
        }
    }

    function exportPDF() {
        const datasets = getDatasets();
        if (datasets.length === 0) {
            alert("Faça o upload de um arquivo de dados antes de imprimir.");
            return;
        }

        let missing = [];
        if (!imgDataLayout) {
            missing.push("Layout Analítico");
            document.getElementById('upload-zone-layout').classList.add('missing-alert');
        }
        if (!imgDataLink) {
            missing.push("Disponibilidade do Link");
            document.getElementById('upload-zone-link').classList.add('missing-alert');
        }

        if (missing.length > 0) {
            alert(`⚠️ OBRIGATÓRIO: Anexe a(s) imagem(ns) de ${missing.join(" e ")} antes de imprimir o relatório.`);
            return;
        }

        window.print();
    }
</script>

</body>
</html>
