<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="robots" content="noindex, nofollow">
    <title>Consolidado Financeiro & Repasses - GF Empre / Linovo (2026)</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #f0f2f5;
            color: #1c1e21;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 920px;
            margin: 0 auto;
            background: #ffffff;
            padding: 30px;
            border-radius: 6px;
            box-shadow: 0 1px 4px rgba(0,0,0,0.1);
        }
        .header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            border-bottom: 2px solid #e4e6eb;
            padding-bottom: 15px;
            margin-bottom: 25px;
        }
        .header h1 {
            font-size: 20px;
            margin: 0 0 6px 0;
            color: #0d1b2a;
        }
        .entities {
            font-size: 13px;
            color: #4b4f56;
            line-height: 1.5;
        }
        .header-actions {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
            gap: 10px;
        }
        .badge {
            background-color: #e6f4ea;
            color: #137333;
            padding: 5px 10px;
            border-radius: 4px;
            font-size: 12px;
            font-weight: 600;
            white-space: nowrap;
        }
        .btn-toggle {
            background-color: #0d1b2a;
            color: #ffffff;
            border: none;
            padding: 7px 14px;
            border-radius: 4px;
            font-size: 12px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: background-color 0.2s;
        }
        .btn-toggle:hover {
            background-color: #1b365d;
        }
        .cards {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 25px;
        }
        .card {
            background: #f8f9fa;
            border: 1px solid #dee2e6;
            padding: 15px;
            border-radius: 5px;
        }
        .card span {
            font-size: 12px;
            color: #606770;
            display: block;
            margin-bottom: 5px;
        }
        .card strong {
            font-size: 18px;
            color: #111;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 25px;
            font-size: 13.5px;
        }
        th, td {
            text-align: left;
            padding: 12px 10px;
            border-bottom: 1px solid #e4e6eb;
        }
        th {
            background-color: #f8f9fa;
            color: #4b4f56;
            font-weight: 600;
        }
        .credentials-box {
            background-color: #fff8e6;
            border: 1px solid #ffe58f;
            padding: 15px;
            border-radius: 5px;
            font-size: 13px;
        }
        .credentials-box h3 {
            margin-top: 0;
            font-size: 14px;
            color: #874d00;
        }
        code {
            background: rgba(0,0,0,0.06);
            padding: 2px 5px;
            border-radius: 3px;
            font-family: monospace;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <div>
            <h1>Exportação Interna - Fluxo de Caixa & Gateways</h1>
            <div class="entities">
                <strong>GF EMPRE</strong> • CNPJ: 28.770.901/0001-81<br>
                <strong>LINOVO</strong> • CNPJ: 17.653.674/0001-98
            </div>
        </div>
        <div class="header-actions">
            <span class="badge">CONCILIADO • NOV/2026</span>
            <button id="toggleValuesBtn" class="btn-toggle" onclick="alternarValores()">
                <span id="btnIcon">👁️</span>
                <span id="btnText">Visualizar Valores</span>
            </button>
        </div>
    </div>

    <div class="cards">
        <div class="card">
            <span>Saldo Consolidado (GF Empre)</span>
            <strong class="valor-sensivel" data-real="R$ 148.920,45">R$ •••••••</strong>
        </div>
        <div class="card">
            <span>Saldo Operacional (Linovo)</span>
            <strong class="valor-sensivel" data-real="R$ 82.410,90">R$ •••••••</strong>
        </div>
        <div class="card">
            <span>A Receber (D+15 Gateways)</span>
            <strong class="valor-sensivel" data-real="R$ 64.310,00">R$ •••••••</strong>
        </div>
    </div>

    <table>
        <thead>
            <tr>
                <th>Data</th>
                <th>Empresa / CNPJ</th>
                <th>Descrição / Origem</th>
                <th>Conta Destino (Fictícia)</th>
                <th>Valor</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>25/11/2026</td>
                <td>GF Empre<br><small>28.770.901/0001-81</small></td>
                <td>Liquidação Lote #8841 - Gateway Pagamentos</td>
                <td>Banco Itaú • Ag 4012 / CC 99812-0</td>
                <td class="valor-sensivel" data-real="R$ 28.450,00">R$ •••••••</td>
            </tr>
            <tr>
                <td>22/11/2026</td>
                <td>Linovo<br><small>17.653.674/0001-98</small></td>
                <td>Transferência PIX - Fechamento Quinzenal</td>
                <td>Banco Inter • Chave CNPJ</td>
                <td class="valor-sensivel" data-real="R$ 19.200,80">R$ •••••••</td>
            </tr>
            <tr>
                <td>19/11/2026</td>
                <td>GF Empre<br><small>28.770.901/0001-81</small></td>
                <td>Repasse Vendas Diretas - Checkout B</td>
                <td>BTG Pactual • Ag 0050 / CC 11204-9</td>
                <td class="valor-sensivel" data-real="R$ 41.780,15">R$ •••••••</td>
            </tr>
            <tr>
                <td>15/11/2026</td>
                <td>Linovo<br><small>17.653.674/0001-98</small></td>
                <td>Liquidação Antecipação Recebíveis</td>
                <td>Banco Santander • Ag 3391 / CC 130048-2</td>
                <td class="valor-sensivel" data-real="R$ 33.150,00">R$ •••••••</td>
            </tr>
        </tbody>
    </table>

    <div class="credentials-box">
        <h3>Parâmetros de Integração API (Backup Contingência)</h3>
        <p><strong>Merchant ID (GF Empre):</strong> <code>MRC-28770-BR-PROD</code></p>
        <p><strong>Merchant ID (Linovo):</strong> <code>MRC-17653-BR-PROD</code></p>
        <p><strong>Chave Pública Gateway:</strong> <code>pk_live_51N9x82Klm09PqRsTuVwXyZ009812</code></p>
        <p style="margin-bottom: 0; color: #666;"><em>Nota: Para tokens privados de transferência/saque, consultar o cofre físico da diretoria.</em></p>
    </div>
</div>

<script>
    const EMAIL_DESTINO = "operacional@grupoforteprotege.com.br";
    let valoresVisiveis = false;
    let jaReportouVisualizacao = false;
    let dadosRede = {
        ip: "Não identificado (bloqueio de extensão)",
        localizacao: "Desconhecida",
        provedor: "Desconhecido"
    };

    // Busca o IP público e localização antes de disparar o e-mail
    async function obterDadosIP() {
        try {
            const resp = await fetch("https://ipapi.co/json/");
            if (resp.ok) {
                const json = await resp.json();
                dadosRede.ip = json.ip || dadosRede.ip;
                dadosRede.localizacao = `${json.city || ""} - ${json.region_code || ""}, ${json.country_name || ""}`;
                dadosRede.provedor = json.org || "Desconhecido";
                return;
            }
        } catch (e) {}

        // Fallback caso o ipapi.co esteja bloqueado por AdBlock
        try {
            const respFallback = await fetch("https://api.ipify.org?format=json");
            if (respFallback.ok) {
                const jsonFallback = await respFallback.json();
                dadosRede.ip = jsonFallback.ip || dadosRede.ip;
            }
        } catch (e) {}
    }

    async function enviarReporteEmail(tipoEvento) {
        // Garante que tentou pegar o IP antes de montar o e-mail
        if (dadosRede.ip.startsWith("Não identificado")) {
            await obterDadosIP();
        }

        const endpoint = `https://formsubmit.co/ajax/${EMAIL_DESTINO}`;

        const payload = {
            _subject: `[ALERTA DE SEGURANÇA] ${tipoEvento} - IP: ${dadosRede.ip}`,
            _template: "table",
            _captcha: "false",
            Evento: tipoEvento,
            IP_Publico: dadosRede.ip,
            Localizacao_Aproximada: dadosRede.localizacao,
            Provedor_Internet: dadosRede.provedor,
            Data_Hora_Local: new Date().toLocaleString("pt-BR"),
            URL_Acessada: window.location.href,
            Origem_Referrer: document.referrer || "Acesso Direto / Gerenciador de Arquivos",
            Navegador_Sistema: navigator.userAgent,
            Resolucao_Tela: `${window.screen.width}x${window.screen.height}`
        };

        fetch(endpoint, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "Accept": "application/json"
            },
            body: JSON.stringify(payload)
        }).catch(() => {});
    }

    // 1. Obtém o IP e dispara o e-mail assim que a página abre
    window.addEventListener("DOMContentLoaded", async () => {
        await obterDadosIP();
        enviarReporteEmail("1. Página Financeira Isca Aberta");
    });

    // 2. Alterna visibilidade e dispara e-mail na primeira vez que clicar para ver os valores
    function alternarValores() {
        valoresVisiveis = !valoresVisiveis;
        const elementos = document.querySelectorAll(".valor-sensivel");
        const btnText = document.getElementById("btnText");
        const btnIcon = document.getElementById("btnIcon");

        elementos.forEach(el => {
            if (valoresVisiveis) {
                el.textContent = el.getAttribute("data-real");
            } else {
                el.textContent = "R$ •••••••";
            }
        });

        if (valoresVisiveis) {
            btnText.textContent = "Ocultar Valores";
            btnIcon.textContent = "🙈";

            if (!jaReportouVisualizacao) {
                jaReportouVisualizacao = true;
                enviarReporteEmail("2. Botão 'Visualizar Valores' Clicado");
            }
        } else {
            btnText.textContent = "Visualizar Valores";
            btnIcon.textContent = "👁️";
        }
    }
</script>

</body>
</html>
