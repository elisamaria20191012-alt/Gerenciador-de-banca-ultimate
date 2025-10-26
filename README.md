# Gerenciador-de-banca-ultimate
Gerenciador 
<!DOCTYPE html>
<html lang="pt-PT">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestor de Banca</title>
    <!-- Carregamento do Tailwind CSS para estilização -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Carregamento do Chart.js para o Gráfico -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <style>
        :root {
            --color-primary: #10b981; /* Esmeralda 500 (vitória) */
            --color-secondary: #f43f5e; /* Rosa 500 (derrota) */
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            transition: background-color 0.3s;
        }
        .card {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 4, 0, 0.05);
            transition: background-color 0.3s, box-shadow 0.3s;
        }
        .btn-win {
            background-color: var(--color-primary);
            transition: all 0.15s;
        }
        .btn-win:hover {
            background-color: #059669; /* Esmeralda 600 */
            transform: translateY(-1px);
        }
        .btn-loss {
            background-color: var(--color-secondary);
            transition: all 0.15s;
        }
        .btn-loss:hover {
            background-color: #e11d48; /* Rosa 600 */
            transform: translateY(-1px);
        }
        /* CLASSE PARA DESTAQUE DE ERRO */
        .error-highlight {
            border-color: var(--color-secondary) !important; 
            box-shadow: 0 0 0 3px rgba(244, 63, 94, 0.5) !important;
        }
        #bankrollChartContainer {
            position: relative;
            height: 40vh; /* Altura responsiva */
            width: 100%;
        }
        .llm-loading {
            position: relative;
            pointer-events: none;
            opacity: 0.8;
        }
        .llm-loading::after {
            content: '';
            position: absolute;
            left: 50%;
            top: 50%;
            width: 16px;
            height: 16px;
            border: 2px solid #fff;
            border-top-color: transparent;
            border-radius: 50%;
            animation: spin 1s ease-in-out infinite;
            margin-left: -8px;
            margin-top: -8px;
        }
        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* DARK MODE STYLES: MELHOR CONTRASTE */
        .dark {
            background-color: #121212; /* Fundo muito escuro */
        }
        .dark .card {
            background-color: #1f2937; /* Cinza 800 */
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.3);
        }
        .dark body, .dark .text-gray-800, .dark .text-gray-700, .dark .text-gray-900 {
            color: #ffffff; /* Texto principal branco */
        }
        .dark .text-gray-500, .dark .text-gray-600 {
            color: #e5e7eb; /* Cinza 100 para texto secundário (muito visível) */
        }
        .dark .border-gray-400 {
            border-color: #4b5563;
        }
        .dark .bg-gray-50 {
            background-color: #1f2937;
        }
        .dark .border-gray-300 {
            border-color: #4b5563;
            background-color: #4b5563; /* Cor de fundo dos inputs escurecida */
        }
        .dark input, .dark select {
            background-color: #374151; /* Cor de fundo dos inputs */
            color: #ffffff;
            border-color: #4b5563;
        }
        .dark .table-header-bg { /* Nova classe para o cabeçalho da tabela */
            background-color: #374151; /* Mais escuro que o bg-gray-50 original */
        }
        .dark .table-body-bg {
             background-color: #1f2937;
        }
        /* Cor de texto forcada para o modo claro */
        .text-black {
            color: #000000;
        }
        /* Estilos específicos para inputs condicionais */
        .risk-input-group {
            display: none;
        }
        .risk-input-group.active {
            display: block;
        }
        
        /* Estilos para o Seletor Segmentado (Tabs) */
        .risk-mode-btn-active {
            background-color: #4f46e5; /* Indigo 600 */
            color: white;
            z-index: 10;
        }
        .dark .risk-mode-btn-active {
            background-color: #6366f1; /* Indigo 500 para dark mode */
        }
    </style>
</head>
<body class="p-4 sm:p-8">

    <div id="app" class="max-w-6xl mx-auto space-y-8">
        <header class="text-center p-6 card flex justify-between items-center">
            <div class="flex flex-col items-start">
                <h1 class="text-3xl font-extrabold text-gray-800">📊 Gestor de Banca</h1>
                <p class="text-gray-500 mt-1 text-sm">Controlo de Risco Fixo por Ciclo.</p>
                <p id="userIdDisplay" class="text-xs text-gray-400 mt-1">ID Usuário: Carregando...</p>
            </div>
            
            <!-- Botão/Switch de Modo Noturno -->
            <div class="flex items-center space-x-2">
                <span class="text-gray-500 text-sm">Modo Noturno</span>
                <label for="darkModeToggle" class="relative inline-flex items-center cursor-pointer">
                    <input type="checkbox" id="darkModeToggle" class="sr-only peer" onclick="window.toggleDarkMode()">
                    <div class="w-11 h-6 bg-gray-200 rounded-full peer peer-focus:ring-2 peer-focus:ring-indigo-500 peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-0.5 after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-indigo-600"></div>
                </label>
            </div>
        </header>
        
        <!-- ALERTA STOP LOSS/WIN (Será preenchido pelo JavaScript) -->
        <div id="stopLimitAlert">
            <!-- Alerta aparece aqui -->
        </div>

        <!-- Secção de Configurações de Risco -->
        <div class="p-6 card border-l-4 border-indigo-500">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">⚙️ Configurações da Banca Atual</h2>
            <div class="grid grid-cols-1 md:grid-cols-6 gap-4">
                
                <!-- 1. Seletor de Modo de Risco (Segmented Control) -->
                <div class="md:col-span-2"> 
                    <label class="block text-sm font-medium text-gray-700 mb-1">Modo de Risco</label>
                    <div id="riskModeSelector" class="flex rounded-lg shadow-sm overflow-hidden border border-gray-300 dark:border-gray-700">
                        <button data-mode="percentage" 
                                onclick="window.setRiskMode('percentage')"
                                class="risk-mode-btn flex-1 py-2 text-sm font-medium transition duration-150 ease-in-out text-center">
                            Porcentagem (%)
                        </button>
                        <button data-mode="fixed" 
                                onclick="window.setRiskMode('fixed')"
                                class="risk-mode-btn flex-1 py-2 text-sm font-medium transition duration-150 ease-in-out text-center">
                            Mão Fixa
                        </button>
                    </div>
                </div>
                
                <!-- 2. Input Condicional: Porcentagem de Risco (Visível no modo 'percentage') -->
                <div id="percentageRiskGroup" class="col-span-1 risk-input-group active">
                    <label for="riskPercentageInput" class="block text-sm font-medium text-gray-700">Risco Máximo da Banca (%)</label>
                    <div class="relative mt-1 rounded-md shadow-sm">
                        <input type="number" id="riskPercentageInput" min="0" step="0.1"
                                class="block w-full rounded-md border-gray-300 pr-10 focus:border-indigo-500 focus:ring-indigo-500"
                                onchange="window.updateSettings('riskPercentage', this.value)" oninput="window.updateSettings('riskPercentage', this.value)">
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500">%</span>
                        </div>
                    </div>
                </div>

                <!-- 3. Input Condicional: Valor da Mão Fixa (Visível no modo 'fixed') -->
                 <div id="fixedUnitGroup" class="col-span-1 risk-input-group">
                    <label for="fixedUnitValueInput" class="block text-sm font-medium text-gray-700">Valor da Unidade (Mão Fixa)</label>
                    <div class="relative mt-1 rounded-md shadow-sm">
                        <!-- Alterado para type="text" para aceitar vírgulas -->
                        <input type="text" id="fixedUnitValueInput" placeholder="Ex: 5,00"
                                class="block w-full rounded-md border-gray-300 pr-10 focus:border-indigo-500 focus:ring-indigo-500"
                                onchange="window.handleFixedUnitInput(this.value)" oninput="window.handleFixedUnitInput(this.value)">
                        <div id="fixedUnitCurrency" class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500">$</span>
                        </div>
                    </div>
                </div>

                <!-- 4. Input Retorno % -->
                <div>
                    <label for="returnPercentageInput" class="block text-sm font-medium text-gray-700">Retorno da Operação (Pay-out %)</label>
                    <div class="relative mt-1 rounded-md shadow-sm">
                        <input type="number" id="returnPercentageInput" min="0" step="0.1"
                                class="block w-full rounded-md border-gray-300 pr-10 focus:border-indigo-500 focus:ring-indigo-500"
                                onchange="window.updateSettings('returnPercentage', this.value)" oninput="window.updateSettings('returnPercentage', this.value)">
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500">%</span>
                        </div>
                    </div>
                </div>
                
                <!-- 5. Input Stop Loss % -->
                <div>
                    <label for="stopLossPctInput" class="block text-sm font-medium text-gray-700">Stop Loss (%)</label>
                    <div class="relative mt-1 rounded-md shadow-sm">
                        <input type="number" id="stopLossPctInput" min="0" step="0.1"
                                class="block w-full rounded-md border-gray-300 pr-10 focus:border-indigo-500 focus:ring-indigo-500"
                                onchange="window.updateSettings('stopLossPct', this.value)" oninput="window.updateSettings('stopLossPct', this.value)">
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500">%</span>
                        </div>
                    </div>
                </div>
                
                <!-- 6. Input Stop Win % -->
                <div>
                    <label for="stopWinPctInput" class="block text-sm font-medium text-gray-700">Stop Win (%)</label>
                    <div class="relative mt-1 rounded-md shadow-sm">
                        <input type="number" id="stopWinPctInput" min="0" step="0.1"
                                class="block w-full rounded-md border-gray-300 pr-10 focus:border-indigo-500 focus:ring-indigo-500"
                                onchange="window.updateSettings('stopWinPct', this.value)" oninput="window.updateSettings('stopWinPct', this.value)">
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center pr-3">
                            <span class="text-gray-500">%</span>
                        </div>
                    </div>
                </div>
                
                <!-- 7. Seletor de Moeda -->
                <div>
                    <label for="currencyInput" class="block text-sm font-medium text-gray-700">Moeda da Banca</label>
                    <select id="currencyInput" 
                            class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500"
                            onchange="window.switchBankroll(this.value)">
                        <option value="USD">Dólar (USD)</option>
                        <option value="EUR">Euro (€)</option>
                        <option value="BRL">Real (R$)</option>
                    </select>
                </div>

            </div>
        </div>

        <!-- Secção de Dados Chave e Regra de Risco / 3 -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-6 gap-4">
            <!-- 1. Banca Inicial (Input) -->
            <div class="p-5 card border-l-4 border-gray-400">
                <label for="initialBankrollInput" class="block text-sm font-medium text-gray-500">Banca Inicial (Ref.)</label>
                <!-- ALTERADO PARA TYPE="TEXT" PARA PERMITIR VÍRGULAS -->
                <input type="text" id="initialBankrollInput" placeholder="Ex: 1.000,00"
                       class="mt-1 block w-full text-xl font-semibold border-none focus:ring-0 p-0 text-gray-700"
                       onchange="window.handleBankrollInput(this.value)" 
                       oninput="window.handleBankrollInput(this.value)">
            </div>

            <!-- 2. Banca Atual (Display) -->
            <div class="p-5 card border-l-4 border-green-500">
                <p class="text-sm font-medium text-gray-500">Banca Atual (Saldo)</p>
                <p id="currentBankrollDisplay" class="mt-1 text-2xl font-bold text-green-600">$ 0,00</p>
            </div>

            <!-- 3. Risco Máximo Total (Calculado FIXO por Ciclo) -->
            <div class="p-5 card border-l-4 border-red-500">
                <p class="text-sm font-medium text-gray-500" id="maxRiskLabel">Risco Máximo / Operação</p>
                <p id="maxRiskTotalDisplay" class="mt-1 text-2xl font-bold text-red-600">$ 0,00</p>
            </div>

            <!-- 4. Valor da Unidade (Calculado FIXO por Ciclo) -->
            <div class="p-5 card border-l-4 border-orange-500">
                <p class="text-sm font-medium text-gray-500" id="unitStakeLabel">Entrada Unidade</p>
                <p id="unitStakeDisplay" class="mt-1 text-2xl font-bold text-orange-600">$ 0,00</p>
            </div>

             <!-- 5. Distância para Stop Loss -->
            <div class="p-5 card border-l-4 border-red-700">
                <p class="text-sm font-medium text-gray-500" id="stopLossDistanceLabel">Falta para Stop Loss (5%)</p>
                <p id="stopLossDistanceDisplay" class="mt-1 text-xl font-bold text-red-700">$ 0,00</p>
            </div>

            <!-- 6. Distância para Stop Win -->
            <div class="p-5 card border-l-4 border-green-700">
                <p class="text-sm font-medium text-gray-500" id="stopWinDistanceLabel">Falta para Stop Win (5%)</p>
                <p id="stopWinDistanceDisplay" class="mt-1 text-xl font-bold text-green-700">$ 0,00</p>
            </div>
        </div>
        
        <!-- Secção de Análise de Risco Estratégico (Gemini AI) -->
        <div class="p-5 card border-l-4 border-indigo-700">
            <h2 class="text-xl font-semibold text-gray-800 mb-4 flex items-center justify-between">
                Consultoria de Risco (Gemini AI)
                <button id="btnLLMAnalysis" onclick="window.runLLMAnalysis()" 
                        class="bg-indigo-600 text-white font-medium py-2 px-4 rounded-lg shadow-md hover:bg-indigo-700 transition duration-150 text-sm flex items-center">
                    <span id="llmText">✨ Analisar Risco Estratégico</span>
                </button>
            </h2>
             <div id="llmAnalysisOutput" class="p-3 bg-gray-50 border border-gray-200 rounded-lg text-gray-600 dark:bg-gray-800 dark:text-gray-300 mt-3 hidden">
                <!-- Output da análise LLM aqui -->
                <p class="text-sm font-medium text-gray-500">Aguardando a primeira análise...</p>
            </div>
        </div>

        <!-- Sugestão de Próximo Investimento (Gale) -->
        <div class="p-5 card border-l-4 border-yellow-500 flex justify-between items-center max-w-lg">
            <div>
                <p class="text-sm font-medium text-gray-500">Próximo Investimento Sugerido (Gale)</p>
                <p id="nextGaleDisplay" class="mt-1 text-xl font-bold text-yellow-700">Unidade Padrão</p>
            </div>
        </div>
        
        <!-- Botão de Reinício e Métricas -->
        <div class="grid grid-cols-1 sm:grid-cols-4 gap-4">
             <!-- Botão de Reinício de Ciclo de Stops -->
            <div class="p-2 card border-l-4 border-indigo-700 sm:col-span-1">
                 <button onclick="window.resetStopCycle()" 
                        class="w-full h-full bg-indigo-500 text-white font-medium py-2 px-4 rounded-lg shadow-md hover:bg-indigo-600 transition duration-150 text-sm flex items-center justify-center">
                    🔨 Reiniciar Ciclo de Stops
                </button>
            </div>
            
            <!-- 5. Total de Vitórias -->
            <div class="p-5 card border-l-4 border-green-700 text-center">
                <p class="text-sm font-medium text-gray-500">Vitórias (W)</p>
                <p id="winCountDisplay" class="mt-1 text-3xl font-bold text-green-700">0</p>
            </div>
             <!-- 6. Total de Derrotas -->
            <div class="p-5 card border-l-4 border-red-700 text-center">
                <p class="text-sm font-medium text-gray-500">Derrotas (L)</p>
                <p id="lossCountDisplay" class="mt-1 text-3xl font-bold text-red-700">0</p>
            </div>
             <!-- 7. Taxa de Acerto (Win Rate) -->
            <div class="p-5 card border-l-4 border-blue-500 text-center">
                <p class="text-sm font-medium text-gray-500">Taxa de Vitórias (W%)</p>
                <p id="winRateDisplay" class="mt-1 text-3xl font-bold text-blue-600">0.00%</p>
            </div>
        </div>
        
        <!-- Gráfico de Crescimento da Banca -->
        <div class="p-6 card">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">📈 Evolução da Banca</h2>
            <div id="bankrollChartContainer">
                <canvas id="bankrollChart"></canvas>
            </div>
        </div>
        
        <!-- Secção de Registo Rápido (Operações) -->
        <div class="p-6 card">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">⚡ Registo Rápido (Estratégias)</h2>
            
            <!-- Linha 1: Unidade Padrão -->
            <div class="mb-6" id="unidadePadrãoSection">
                <h3 class="text-lg font-semibold text-gray-700 mb-2 border-b pb-1">Unidade Padrão</h3>
                <p class="text-sm text-gray-600 mb-4">
                    Lucro/perda baseados no **Valor da Unidade** (Risco/3) fixo por ciclo. (Lucro = Stake x Pay-out %)
                </p>
                <div class="flex flex-wrap gap-4">
                    <!-- Vitória Padrão -->
                    <button id="btnUnidadeWin" onclick="window.registerAutoTransaction(true, 0)" 
                            class="btn-win text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>
                    <!-- Derrota Padrão -->
                    <button id="btnUnidadeLoss" onclick="window.registerAutoTransaction(false, 0)" 
                            class="btn-loss text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>
                </div>
            </div>

            <!-- Linha 2: Estratégia GALE (Recuperação) -->
            <div class="mb-6" id="galeSection">
                <h3 class="text-lg font-semibold text-gray-700 mb-2 border-b pb-1">Estratégia Gale (Recuperação)</h3>
                <p class="text-sm text-gray-600 mb-4 text-orange-600 font-medium">
                    O investimento é calculado para **cobrir perdas acumuladas** e garantir o **lucro padrão da unidade** (baseado no Pay-out).
                </p>
                <div class="flex flex-wrap gap-4">
                    <!-- Gale 1 (Investimento: Recuperação) -->
                    <button id="btnGale1Win" onclick="window.registerAutoTransaction(true, 1)" 
                            class="btn-win text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>
                    <button id="btnGale1Loss" onclick="window.registerAutoTransaction(false, 1)" 
                            class="btn-loss text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>

                    <!-- Gale 2 (Investimento: Recuperação Total) -->
                    <button id="btnGale2Win" onclick="window.registerAutoTransaction(true, 2)" 
                            class="btn-win text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>
                    <button id="btnGale2Loss" onclick="window.registerAutoTransaction(false, 2)" 
                            class="btn-loss text-white font-medium py-3 px-6 rounded-lg shadow-md hover:shadow-lg w-full sm:w-auto text-left">
                        <!-- Conteúdo será preenchido pelo JS -->
                    </button>
                </div>
            </div>
            
            <!-- Secção de Transação Manual -->
            <div class="mt-8 pt-4 border-t border-gray-200">
                <h3 class="text-lg font-semibold text-gray-700 mb-4">✍️ Registo Manual</h3>
                <div class="grid grid-cols-1 sm:grid-cols-4 gap-4 items-end">
                    <!-- Input Valor -->
                    <div class="sm:col-span-2">
                        <label for="manualValueInput" class="block text-sm font-medium text-gray-700">Valor da Transação (Ganho ou Perda)</label>
                        <input type="number" id="manualValueInput" placeholder="Ex: 5.50 (ganho) ou -3.00 (perda)"
                            class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500">
                    </div>
                    <!-- Input Descrição -->
                    <div class="sm:col-span-1">
                        <label for="manualDescriptionInput" class="block text-sm font-medium text-gray-700">Descrição (Opcional)</label>
                        <input type="text" id="manualDescriptionInput" placeholder="Gale 1 - Eur/Usd"
                            class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-500 focus:ring-indigo-500">
                    </div>
                    <!-- Botão de Registo Manual -->
                    <div class="sm:col-span-1">
                        <button onclick="window.registerManualTransaction()"
                                class="w-full bg-gray-600 text-white font-medium py-2.5 px-4 rounded-lg shadow-md hover:bg-gray-700 transition duration-150">
                            Registar Manualmente
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Tabela de Histórico de Transações -->
        <div class="p-6 card">
            <h2 class="text-xl font-semibold text-gray-800 mb-4">📜 Histórico de Transações</h2>
            <div class="overflow-x-auto">
                <table class="min-w-full divide-y divide-gray-200">
                    <thead>
                        <tr>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider table-header-bg rounded-tl-lg">Data</th>
                            <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider table-header-bg">Descrição</th>
                            <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider table-header-bg">Valor</th>
                            <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider table-header-bg">Saldo (Acum.)</th>
                            <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider table-header-bg rounded-tr-lg">Ação</th>
                        </tr>
                    </thead>
                    <tbody id="transactionsTableBody" class="bg-white divide-y divide-gray-200 table-body-bg">
                        <!-- Linhas de transação aqui -->
                        <tr>
                            <td colspan="5" class="px-6 py-4 whitespace-nowrap text-sm text-gray-500 text-center">Nenhuma transação registada ainda.</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        
    </div> <!-- Fim de #app -->

    <!-- Modal de Alerta Customizado (para substituir alert() e confirm()) -->
    <div id="customModal" class="fixed inset-0 bg-gray-900 bg-opacity-75 z-50 flex items-center justify-center hidden">
        <div class="bg-white dark:bg-gray-800 p-6 rounded-xl shadow-2xl max-w-sm w-full transform transition-all scale-100 dark:text-white">
            <h3 id="modalTitle" class="text-xl font-bold mb-4 text-gray-900 dark:text-white">Alerta</h3>
            <p id="modalMessage" class="text-gray-700 dark:text-gray-300 mb-6">Esta é uma mensagem de teste.</p>
            <div class="flex justify-end space-x-3">
                <button id="modalConfirmButton" class="px-4 py-2 bg-indigo-600 text-white font-semibold rounded-lg hover:bg-indigo-700 transition duration-150 hidden">
                    Confirmar
                </button>
                 <button id="modalCancelButton" class="px-4 py-2 bg-gray-300 text-gray-800 font-semibold rounded-lg hover:bg-gray-400 transition duration-150 hidden">
                    Cancelar
                </button>
                <button id="modalCloseButton" class="px-4 py-2 bg-gray-200 text-gray-700 font-semibold rounded-lg hover:bg-gray-300 transition duration-150 dark:bg-gray-700 dark:text-gray-100 dark:hover:bg-gray-600">
                    Fechar
                </button>
            </div>
        </div>
    </div>


    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot, runTransaction, setLogLevel, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Variáveis globais de ambiente (MANDATÓRIAS)
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
        
        // Variáveis Firebase
        let app, db, auth, userId;
        let unsubscribe; // Para o listener do Firestore

        setLogLevel('Debug'); // Habilitar logs para o Firestore

        // --- Variáveis de Estado (State) ---
        const DEFAULT_STATE = {
            settings: {
                initialBankroll: 0.00, // COMEÇA ZERADA
                riskMode: 'percentage', // NOVO: 'percentage' ou 'fixed'
                riskPercentage: 5.0,
                fixedUnitValue: 5.00, // NOVO: Valor da mão fixa (se riskMode='fixed')
                returnPercentage: 87.0,
                stopLossPct: 5.0,
                stopWinPct: 5.0,
                currency: 'BRL',
                currencySymbol: 'R$',
            },
            transactions: [], // { id, timestamp, value, description, isWin, level, bankrollAfter }
            metrics: {
                currentBankroll: 0.00,
                maxRiskTotal: 0.00,
                unitStake: 0.00,
                winCount: 0,
                lossCount: 0,
                consecutiveLosses: 0,
                stopLossTarget: 0.00,
                stopWinTarget: 0.00,
                stopLossDistance: 0.00,
                stopWinDistance: 0.00,
            },
        };
        let state = JSON.parse(JSON.stringify(DEFAULT_STATE)); // Clonar o estado inicial
        
        let bankrollChart = null;
        let isBankrollInputFocused = false; 
        let isFixedUnitInputFocused = false; 

        // --- Helpers de UI e Formatação ---

        /**
         * Exibe o modal de alerta customizado.
         */
        function showCustomModal(title, message, type = 'alert') {
            return new Promise(resolve => {
                const modal = document.getElementById('customModal');
                const titleEl = document.getElementById('modalTitle');
                const messageEl = document.getElementById('modalMessage');
                const closeBtn = document.getElementById('modalCloseButton');
                const confirmBtn = document.getElementById('modalConfirmButton');
                const cancelBtn = document.getElementById('modalCancelButton');

                titleEl.textContent = title;
                messageEl.textContent = message;

                // Limpa Listeners e botões
                closeBtn.onclick = () => { modal.classList.add('hidden'); resolve(false); };
                confirmBtn.onclick = null;
                cancelBtn.onclick = null;
                confirmBtn.classList.add('hidden');
                cancelBtn.classList.add('hidden');
                closeBtn.classList.remove('hidden');

                if (type === 'confirm') {
                    closeBtn.classList.add('hidden'); // Oculta o 'Fechar' se for confirmação
                    confirmBtn.classList.remove('hidden');
                    cancelBtn.classList.remove('hidden');

                    confirmBtn.onclick = () => { modal.classList.add('hidden'); resolve(true); };
                    cancelBtn.onclick = () => { modal.classList.add('hidden'); resolve(false); };
                }

                modal.classList.remove('hidden');
            });
        }

        /**
         * Formata um valor numérico para a moeda e idioma configurados.
         * @param {number} value O valor a ser formatado.
         * @returns {string} O valor formatado como string.
         */
        function formatCurrency(value) {
            const { currency } = state.settings;
            return new Intl.NumberFormat('pt-BR', {
                style: 'currency',
                currency: currency,
                minimumFractionDigits: 2,
                maximumFractionDigits: 2,
            }).format(value);
        }
        
        /**
         * Sanitiza o input do usuário (troca vírgula por ponto, remove separadores de milhar).
         * @param {string} value O valor do input.
         * @returns {string} O valor sanitizado para parseFloat.
         */
        function sanitizeInput(value) {
            if (typeof value !== 'string') return value;
            // 1. Remove pontos de milhar (ex: 1.000,00 -> 1000,00)
            let cleaned = value.replace(/\./g, ''); 
            // 2. Substitui a vírgula decimal por ponto decimal (ex: 1000,00 -> 1000.00)
            cleaned = cleaned.replace(/,/g, '.');
            // Remove qualquer caractere que não seja número ou ponto
            cleaned = cleaned.replace(/[^\d.]/g, ''); 
            return cleaned;
        }

        /**
         * Alterna entre modo claro e escuro.
         */
        window.toggleDarkMode = () => {
            const isDark = document.body.classList.toggle('dark');
            localStorage.setItem('darkMode', isDark);
            if (bankrollChart) {
                // Força a recriação do gráfico para atualizar as cores
                updateChart();
            }
        };


        // --- Lógica do Firestore e Persistência ---

        /**
         * Obtém o caminho do documento no Firestore.
         */
        function getBankrollDocRef() {
            if (!db || !userId) return null;
            const currency = state.settings.currency || DEFAULT_STATE.settings.currency;
            const docPath = `/artifacts/${appId}/users/${userId}/bankrolls/${currency}`;
            return doc(db, docPath);
        }

        /**
         * Salva o estado atual (settings e transactions) no Firestore.
         */
        async function saveState() {
            try {
                const docRef = getBankrollDocRef();
                if (docRef) {
                    // Prepara os dados para salvar
                    const dataToSave = {
                        settings: state.settings,
                        transactions: state.transactions,
                        lastUpdated: new Date().toISOString()
                    };
                    await setDoc(docRef, dataToSave);
                    // console.log("Estado salvo com sucesso!");
                }
            } catch (error) {
                console.error("Erro ao salvar estado no Firestore:", error);
            }
        }

        /**
         * Inicializa o listener de dados em tempo real.
         */
        function setupFirestoreListener() {
            if (unsubscribe) {
                unsubscribe(); // Remove listener antigo
            }

            const docRef = getBankrollDocRef(); // Usa a moeda atual do estado
            const currentListeningCurrency = state.settings.currency; 

            if (docRef) {
                unsubscribe = onSnapshot(docRef, (docSnapshot) => {
                    if (docSnapshot.exists()) {
                        const loadedData = docSnapshot.data();
                        
                        // CRÍTICO: Atualiza o estado SOMENTE se ainda estivermos na moeda esperada
                        if (state.settings.currency !== currentListeningCurrency) {
                            console.log(`Ignorando dados do listener para ${currentListeningCurrency}. Esperando por ${state.settings.currency}.`);
                            return;
                        }
                        
                        // Atualiza as configurações e transações
                        state.settings = { ...DEFAULT_STATE.settings, ...loadedData.settings }; // Usa DEFAULTS para novas props (fixedUnitValue)
                        state.transactions = loadedData.transactions || [];

                        // Garante que o símbolo da moeda está correto no estado local (após carregar)
                        const currency = state.settings.currency;
                        state.settings.currencySymbol = (currency === 'USD' ? '$' : currency === 'EUR' ? '€' : currency === 'BRL' ? 'R$' : '');
                        
                        updateAll(false); // Não salva, apenas renderiza
                        console.log(`Estado carregado e atualizado pelo listener para ${currentListeningCurrency}.`);
                        
                    } else {
                        // Documento não existe para esta moeda. Inicializa um novo (ZERA a banca).
                        console.log(`Nenhum dado encontrado para ${currentListeningCurrency}. Criando estado inicial (Banca Zerada/Padrão).`);
                        
                        // Preserva a moeda e o símbolo recém-selecionados
                        const newCurrency = state.settings.currency;
                        const newSymbol = state.settings.currencySymbol;
                        
                        // Reset para a estrutura padrão
                        state = JSON.parse(JSON.stringify(DEFAULT_STATE)); 
                        
                        // Aplica a nova moeda
                        state.settings.currency = newCurrency;
                        state.settings.currencySymbol = newSymbol;
                        
                        // Recalcula e Salva o novo estado inicial para criar o documento no Firestore
                        updateAll(true);
                    }
                }, (error) => {
                    console.error("Erro no listener do Firestore:", error);
                });
            }
        }
        
        // --- Funções de Inicialização e Autenticação ---
        
        async function initFirebase() {
            if (!firebaseConfig) {
                console.error("Firebase config is missing.");
                return;
            }
            
            app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);
            
            try {
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
            } catch(error) {
                console.error("Erro de autenticação:", error);
            }

            onAuthStateChanged(auth, (user) => {
                if (user) {
                    userId = user.uid;
                    document.getElementById('userIdDisplay').textContent = `ID Usuário: ${userId}`;
                    setupFirestoreListener(); // Inicia o listener após autenticação (e carrega o estado)
                } else {
                    document.getElementById('userIdDisplay').textContent = 'ID Usuário: Não Autenticado';
                    // Se a autenticação falhar, usamos um ID aleatório para dados locais temporários
                    userId = crypto.randomUUID(); 
                    console.warn("Usuário não autenticado. Usando ID temporário.");
                    setupFirestoreListener(); // Inicia o listener, mas o docRef usará o ID temporário
                }
            });
        }

        // --- Lógica de Cálculos e Métricas ---

        /**
         * Calcula a stake (entrada) necessária para cobrir perdas e obter lucro padrão.
         * Stake Necessário = (Perdas Acumuladas + Lucro Líquido Desejado) / Payout
         */
        function calculateGaleStake(unitStake, payout, accumulatedLoss) {
            if (payout <= 0 || payout > 1) return unitStake;
            
            // Lucro Líquido Desejado é sempre o Unit Stake (Risco/3)
            const targetProfit = unitStake; 

            // 1. Total que o Stake precisa gerar de LUCRO LÍQUIDO
            const requiredNetProfit = accumulatedLoss + targetProfit;
            
            // 2. Stake Necessário = Lucro Líquido Requerido / Payout
            const requiredStake = requiredNetProfit / payout; 
            
            return Math.ceil(requiredStake * 100) / 100; // Arredonda para 2 casas decimais
        }


        /**
         * Recalcula todas as métricas financeiras do estado.
         */
        function calculateMetrics() {
            const { initialBankroll, riskMode, riskPercentage, fixedUnitValue, stopLossPct, stopWinPct, returnPercentage } = state.settings;
            const transactions = state.transactions;

            const initial = parseFloat(initialBankroll) || 0;
            const riskPct = parseFloat(riskPercentage) / 100 || 0;
            const slPct = parseFloat(stopLossPct) / 100 || 0;
            const swPct = parseFloat(stopWinPct) / 100 || 0;
            const payoutPct = parseFloat(returnPercentage) / 100 || 0; // Taxa de Payout (como decimal)

            // Validação de Payout e Risco
            let isValidForCalculation = initial > 0 && payoutPct > 0;
            
            let maxRiskTotal = 0;
            let unitStake = 0;

            // 1. Determina Unit Stake e Max Risk com base no Modo de Risco
            if (riskMode === 'percentage') {
                isValidForCalculation = isValidForCalculation && riskPct > 0;
                if (isValidForCalculation) {
                    // REGRA PORCENTAGEM: Risco Máximo = Banca * Risco%
                    maxRiskTotal = initial * riskPct;
                    // REGRA PORCENTAGEM: Unit Stake = Risco Máximo / 3
                    unitStake = maxRiskTotal / 3;
                }
            } else if (riskMode === 'fixed') {
                const fixed = parseFloat(fixedUnitValue) || 0;
                isValidForCalculation = isValidForCalculation && fixed > 0;
                if (isValidForCalculation) {
                    // REGRA FIXA: Unit Stake = Valor Fixo
                    unitStake = fixed;
                    // REGRA FIXA: Risco Máximo = Unit Stake * 3
                    maxRiskTotal = unitStake * 3;
                }
            }


            if (!isValidForCalculation) {
                 // Zera métricas se não houver dados essenciais (exceto currentBankroll)
                Object.assign(state.metrics, DEFAULT_STATE.metrics); 
                state.metrics.currentBankroll = initial + transactions.reduce((sum, t) => sum + t.value, 0);
                return;
            }


            // 2. Banca Atual (Current Bankroll)
            const sumTransactions = transactions.reduce((sum, t) => sum + t.value, 0);
            const currentBankroll = initial + sumTransactions;

            // 3. Contagem W/L e Perdas Consecutivas
            const winCount = transactions.filter(t => t.value > 0).length;
            const lossCount = transactions.filter(t => t.value < 0).length;
            
            let consecutiveLosses = 0;
            for (let i = transactions.length - 1; i >= 0; i--) {
                // Se a transação for negativa (perda), conta a sequência
                if (transactions[i].value < 0) {
                    consecutiveLosses++;
                } else {
                    // Vitória ou transação manual positiva que quebra a sequência
                    break;
                }
            }
            
            // 4. Próximo Gale Sugerido (Usa a taxa de Pay-out atual)
            let nextGaleStake = unitStake;
            let nextGaleLevel = 0;
            
            if (consecutiveLosses === 1) {
                nextGaleLevel = 1;
                const loss0 = unitStake;
                nextGaleStake = calculateGaleStake(unitStake, payoutPct, loss0); 
            } else if (consecutiveLosses === 2) {
                nextGaleLevel = 2;
                const loss0 = unitStake;
                const stake1 = calculateGaleStake(unitStake, payoutPct, loss0);
                const loss1 = stake1;
                const totalLoss = loss0 + loss1;
                
                nextGaleStake = calculateGaleStake(unitStake, payoutPct, totalLoss);
            } else if (consecutiveLosses >= 3) {
                 nextGaleLevel = 3; // Parar após Gale 2 (3 perdas consecutivas)
            }
            
            // 5. Stop Loss/Win Targets e Distância (Sempre baseados em porcentagem da Banca Inicial)
            const stopLossTarget = initial * (1 - slPct);
            const stopWinTarget = initial * (1 + swPct);

            const stopLossDistance = currentBankroll - stopLossTarget; // Negativo se abaixo
            const stopWinDistance = stopWinTarget - currentBankroll; // Negativo se acima

            // Atualiza o objeto metrics
            state.metrics = {
                ...state.metrics,
                currentBankroll: parseFloat(currentBankroll.toFixed(2)),
                maxRiskTotal: parseFloat(maxRiskTotal.toFixed(2)),
                unitStake: parseFloat(unitStake.toFixed(2)),
                winCount,
                lossCount,
                consecutiveLosses,
                nextGaleLevel,
                nextGaleStake: parseFloat(nextGaleStake.toFixed(2)),
                stopLossTarget: parseFloat(stopLossTarget.toFixed(2)),
                stopWinTarget: parseFloat(stopWinTarget.toFixed(2)),
                stopLossDistance: parseFloat(stopLossDistance.toFixed(2)),
                stopWinDistance: parseFloat(stopWinDistance.toFixed(2)),
            };
        }

        // --- Lógica de Transações ---

        /**
         * Registra uma transação automática (Unidade, Gale 1, ou Gale 2).
         */
        window.registerAutoTransaction = async (isWin, level) => {
             // Validação 1: Banca Inicial
             if (!state.settings.initialBankroll || state.settings.initialBankroll <= 0) {
                showCustomModal("Erro de Configuração", "Por favor, defina a Banca Inicial (valor > 0) antes de registrar transações.");
                document.getElementById('initialBankrollInput').classList.add('error-highlight');
                return;
            }
            // Validação 2: Pay-out e Risco
            if (state.settings.returnPercentage <= 0) {
                 showCustomModal("Erro de Retorno", "O Retorno da Operação (Pay-out) deve ser maior que 0.");
                 return;
            }
            if (state.settings.riskMode === 'percentage' && state.settings.riskPercentage <= 0) {
                 showCustomModal("Erro de Risco", "O Risco Máximo da Banca (%) deve ser maior que 0.");
                 return;
            }
            if (state.settings.riskMode === 'fixed' && state.settings.fixedUnitValue <= 0) {
                 showCustomModal("Erro de Risco Fixo", "O Valor da Unidade (Mão Fixa) deve ser maior que 0.");
                 return;
            }
            
            document.getElementById('initialBankrollInput').classList.remove('error-highlight');
            
            const { unitStake, consecutiveLosses } = state.metrics;
            const { returnPercentage } = state.settings;
            // Payout como decimal (ex: 87% -> 0.87)
            const payout = returnPercentage / 100;
            
            let stake, description;
            let transactionValue;
            
            // 1. Determina o Stake (Investimento)
            if (level === 0) {
                stake = unitStake;
                description = "Unidade Padrão";
            } else if (level === 1) {
                if (consecutiveLosses !== 1) {
                    showCustomModal("Sequência Inválida", "Você deve estar em 1 perda consecutiva para usar o GALE 1. Use Unidade Padrão ou GALE 2 se necessário.");
                    return;
                }
                // Stake Gale 1: Recupera L0 (que é o unitStake) + Lucro da Unidade
                stake = calculateGaleStake(unitStake, payout, unitStake);
                description = "GALE 1 (Recuperação)";
            } else if (level === 2) {
                if (consecutiveLosses !== 2) {
                    showCustomModal("Sequência Inválida", "Você deve estar em 2 perdas consecutivas para usar o GALE 2.");
                    return;
                }
                 // Calcula a perda total (L0 + L1)
                const loss0 = unitStake;
                const stake1 = calculateGaleStake(unitStake, payout, loss0);
                const loss1 = stake1;
                const totalLoss = loss0 + loss1;
                
                // Stake Gale 2: Recupera (L0 + L1) + Lucro da Unidade
                stake = calculateGaleStake(unitStake, payout, totalLoss);
                description = "GALE 2 (Recuperação Total)";
            }

            // 2. Determina o Valor da Transação (Ganho/Perda) - Lucro Líquido
            if (isWin) {
                // Lucro Líquido = Stake x Pay-out (Regra Solicitada)
                transactionValue = stake * payout; 
            } else {
                // Perda = -Stake (o valor da Stake é o que é perdido)
                transactionValue = -stake;
            }
            
            // 3. Aplica a Transação
            const newBankroll = state.metrics.currentBankroll + transactionValue;
            const newTransaction = {
                id: crypto.randomUUID(),
                timestamp: Date.now(),
                value: parseFloat(transactionValue.toFixed(2)),
                description: `${description} ${isWin ? '(W)' : '(L)'}`,
                isWin,
                level,
                bankrollAfter: parseFloat(newBankroll.toFixed(2))
            };

            state.transactions.push(newTransaction);
            updateAll(true); // Recalcula, Renderiza, Salva

            // Alerta de Stop se a transação o atingiu
            checkStopLimits(newBankroll);
        };

        /**
         * Registra uma transação manual.
         */
        window.registerManualTransaction = () => {
             if (!state.settings.initialBankroll || state.settings.initialBankroll <= 0) {
                showCustomModal("Erro de Configuração", "Por favor, defina a Banca Inicial (valor > 0) antes de registrar transações.");
                document.getElementById('initialBankrollInput').classList.add('error-highlight');
                return;
            }
            document.getElementById('initialBankrollInput').classList.remove('error-highlight');
            
            const valueInput = document.getElementById('manualValueInput');
            const descInput = document.getElementById('manualDescriptionInput');
            
            const value = parseFloat(valueInput.value);
            const description = descInput.value.trim() || "Registo Manual";

            if (isNaN(value) || value === 0) {
                showCustomModal("Erro", "Por favor, insira um valor válido para a transação.");
                return;
            }

            const newBankroll = state.metrics.currentBankroll + value;
            const isWin = value > 0;

            const newTransaction = {
                id: crypto.randomUUID(),
                timestamp: Date.now(),
                value: parseFloat(value.toFixed(2)),
                description: `${description} ${isWin ? '(W)' : '(L)'}`,
                isWin,
                level: 'Manual',
                bankrollAfter: parseFloat(newBankroll.toFixed(2))
            };

            state.transactions.push(newTransaction);
            valueInput.value = '';
            descInput.value = '';
            
            updateAll(true);
            checkStopLimits(newBankroll);
        };

         /**
         * Remove uma transação pelo seu ID (executada pela UI).
         */
        window.deleteTransaction = async (id) => {
             const confirmed = await showCustomModal("Confirmar Exclusão", "Tem certeza que deseja excluir esta transação? Isso afetará todos os saldos subsequentes.", 'confirm');
             if (!confirmed) return;

             // Filtra a transação para remover
            const initialIndex = state.transactions.findIndex(t => t.id === id);
            if (initialIndex === -1) return; // Não encontrado
            
            // Cria um novo array sem a transação
            const newTransactions = state.transactions.filter(t => t.id !== id);
            state.transactions = newTransactions;

            // O recalculo é tratado pelo updateAll.
            updateAll(true); 
        };

        /**
         * Reinicia o ciclo de Stops e a contagem de perdas consecutivas (útil após um Stop Loss ou Win).
         */
        window.resetStopCycle = async () => {
            const confirmed = await showCustomModal("Confirmar Reinício", "Esta ação reinicia o ciclo de Stop Loss/Win (com a banca atual como referência inicial), a contagem de perdas e o histórico de transações. Deseja continuar?", 'confirm');
            if (!confirmed) return;

            const newInitialBankroll = state.metrics.currentBankroll;

            // 1. Atualiza a Banca Inicial (Referência)
            state.settings.initialBankroll = newInitialBankroll;
            
            // 2. Limpa as Transações (Reinício do ciclo)
            state.transactions = [];

            // 3. Salva o novo estado
            updateAll(true);

            showCustomModal("Ciclo Reiniciado", `O novo ciclo foi iniciado! A Banca Inicial de referência foi ajustada para ${formatCurrency(newInitialBankroll)}.`);
        };


        // --- Lógica de Configurações ---

        /**
         * Atualiza uma configuração de porcentagem ou valor numérico.
         */
        window.updateSettings = (key, value) => {
            // Se o valor estiver vazio ou for nulo, defina para 0 e pare.
            if (value === '' || value === null) {
                state.settings[key] = 0.00;
                updateAll(true);
                return;
            }

            let numValue = parseFloat(value);
            if (isNaN(numValue)) numValue = 0;
            
            // Garante que o valor não é negativo, mas permite 0.
            state.settings[key] = Math.max(0, numValue);
            
            updateAll(true);
        };
        
        /**
         * NOVO: Define o modo de risco e o salva no estado.
         */
        window.setRiskMode = (mode) => {
            state.settings.riskMode = mode;
            updateAll(true);
        };
        
        /**
         * Alterna a visibilidade dos campos de Risco/Mão Fixa e atualiza o estilo dos botões.
         */
        window.toggleRiskInputs = (mode) => {
            const percentageGroup = document.getElementById('percentageRiskGroup');
            const fixedGroup = document.getElementById('fixedUnitGroup');
            const buttons = document.querySelectorAll('.risk-mode-btn');

            // 1. Alterna Visibilidade
            if (mode === 'percentage') {
                percentageGroup.classList.add('active');
                fixedGroup.classList.remove('active');
            } else if (mode === 'fixed') {
                fixedGroup.classList.add('active');
                percentageGroup.classList.remove('active');
            }
            
            // 2. Atualiza Estilo Segmentado
            buttons.forEach(btn => {
                if (btn.getAttribute('data-mode') === mode) {
                    btn.classList.add('risk-mode-btn-active');
                    btn.classList.remove('bg-white', 'text-gray-700', 'hover:bg-gray-50', 'dark:bg-gray-800', 'dark:text-gray-300', 'dark:hover:bg-gray-700');
                } else {
                    btn.classList.remove('risk-mode-btn-active');
                    btn.classList.add('bg-white', 'text-gray-700', 'hover:bg-gray-50', 'dark:bg-gray-800', 'dark:text-gray-300', 'dark:hover:bg-gray-700');
                }
            });
            
            // 3. Atualiza o símbolo da moeda no campo Mão Fixa
            const currencySymbolEl = document.getElementById('fixedUnitCurrency');
            if(currencySymbolEl) currencySymbolEl.querySelector('span').textContent = state.settings.currencySymbol;
        };

        /**
         * Atualiza a banca inicial. Esta é a função que é chamada internamente.
         * @param {number} numValue Valor numérico limpo.
         */
        function updateInitialBankroll(numValue) {
            if (isNaN(numValue) || numValue < 0) {
                numValue = 0; // Garante que nunca é negativo, mas aceita 0
            }
            state.settings.initialBankroll = numValue;
            document.getElementById('initialBankrollInput').classList.remove('error-highlight');
            updateAll(true);
        }

        /**
         * Lida com o input de texto da Banca Inicial (permite vírgulas e pontos)
         * e atualiza o estado interno e as métricas.
         */
        window.handleBankrollInput = (value) => {
            
            // 1. Se o input estiver vazio, defina o estado como 0.00
            if (value === '') {
                updateInitialBankroll(0.00);
                return; 
            }

            // 2. Sanitiza o valor para uso em cálculos (transforma vírgula em ponto e remove pontos de milhar)
            const sanitizedValue = sanitizeInput(value);
            let numValue = parseFloat(sanitizedValue);

            if (!isNaN(numValue)) {
                 // 3. Chama a função interna de atualização com o valor numérico limpo
                updateInitialBankroll(numValue);
            }
        };

        /**
         * NOVO: Lida com o input de texto da Mão Fixa (permite vírgulas e pontos)
         * e atualiza o estado interno e as métricas.
         */
        function updateFixedUnitValue(numValue) {
            if (isNaN(numValue) || numValue < 0) {
                numValue = 0;
            }
            state.settings.fixedUnitValue = numValue;
            document.getElementById('fixedUnitValueInput').classList.remove('error-highlight');
            updateAll(true);
        }
        
        window.handleFixedUnitInput = (value) => {
             // 1. Se o input estiver vazio, defina o estado como 0.00
            if (value === '') {
                updateFixedUnitValue(0.00);
                return;
            }

            // 2. Sanitiza o valor
            const sanitizedValue = sanitizeInput(value);
            let numValue = parseFloat(sanitizedValue);
            
            if (!isNaN(numValue)) {
                // 3. Chama a função interna de atualização com o valor numérico limpo
                updateFixedUnitValue(numValue);
            }
        };


        // Adiciona listeners de foco para controlar a renderização
        document.addEventListener('focusin', (e) => {
            if (e.target.id === 'initialBankrollInput') {
                isBankrollInputFocused = true;
            }
             if (e.target.id === 'fixedUnitValueInput') { // NOVO listener
                isFixedUnitInputFocused = true;
            }
        });
        document.addEventListener('focusout', (e) => {
            if (e.target.id === 'initialBankrollInput') {
                isBankrollInputFocused = false;
                renderUI(); 
            }
             if (e.target.id === 'fixedUnitValueInput') { // NOVO listener
                isFixedUnitInputFocused = false;
                renderUI(); 
            }
        });


        /**
         * Troca a moeda da banca (muda o listener e recarrega os dados).
         */
        window.switchBankroll = (newCurrency) => {
            const oldCurrency = state.settings.currency;
            if (oldCurrency === newCurrency) return;
            
            // 1. Define o novo símbolo localmente
            let symbol;
            switch (newCurrency) {
                case 'USD': symbol = '$'; break;
                case 'EUR': symbol = '€'; break;
                case 'BRL': symbol = 'R$'; break;
                default: symbol = '';
            }
            
            // 2. Salva o estado ATUAL antes de mudar o listener
            saveState();

            // 3. Atualiza a moeda no estado e muda o listener
            state.settings.currency = newCurrency;
            state.settings.currencySymbol = symbol;
            setupFirestoreListener(); // Isso irá carregar o novo estado (salvo ou padrão)
        };

        /**
         * Verifica se o Stop Loss ou Stop Win foram atingidos.
         */
        function checkStopLimits(currentBankroll) {
            const { stopLossTarget, stopWinTarget } = state.metrics;
            const alertEl = document.getElementById('stopLimitAlert');
            alertEl.innerHTML = '';
            
            if (currentBankroll <= stopLossTarget && stopLossTarget > 0) {
                const message = `🚨 STOP LOSS ATINGIDO! A banca atingiu ou caiu abaixo de ${formatCurrency(stopLossTarget)} (${state.settings.stopLossPct}% de perda). Considere parar ou reiniciar o ciclo.`;
                alertEl.innerHTML = `
                    <div class="p-4 rounded-lg bg-red-100 border border-red-400 text-red-700">
                        <p class="font-bold">${message}</p>
                    </div>
                `;
                showCustomModal("STOP LOSS ATINGIDO!", message);
            } else if (currentBankroll >= stopWinTarget && stopWinTarget > 0) {
                 const message = `🎉 STOP WIN ATINGIDO! A banca atingiu ou superou ${formatCurrency(stopWinTarget)} (${state.settings.stopWinPct}% de lucro). Considere parar ou reiniciar o ciclo.`;
                 alertEl.innerHTML = `
                    <div class="p-4 rounded-lg bg-green-100 border border-green-400 text-green-700">
                        <p class="font-bold">${message}</p>
                    </div>
                `;
                showCustomModal("STOP WIN ATINGIDO!", message);
            }
        }
        
        // --- Gemini AI Integration ---

        /**
         * Faz a chamada à Gemini API para análise de risco.
         */
        window.runLLMAnalysis = async () => {
            const btn = document.getElementById('btnLLMAnalysis');
            const llmText = document.getElementById('llmText');
            const outputEl = document.getElementById('llmAnalysisOutput');
            const initialText = llmText.textContent;

            // Evita múltiplas chamadas
            if (btn.classList.contains('llm-loading')) return;
            if (state.settings.initialBankroll <= 0) {
                showCustomModal("Análise Bloqueada", "Defina um valor inicial para a banca antes de executar a análise de risco.");
                document.getElementById('initialBankrollInput').classList.add('error-highlight');
                return;
            }
            document.getElementById('initialBankrollInput').classList.remove('error-highlight');

            btn.classList.add('llm-loading');
            llmText.textContent = 'Analisando...';
            outputEl.classList.remove('hidden');
            outputEl.innerHTML = '<p class="text-sm font-medium text-gray-500">Gerando análise estratégica...</p>';

            const totalOps = state.metrics.winCount + state.metrics.lossCount;
            const winRate = totalOps > 0 ? (state.metrics.winCount / totalOps * 100).toFixed(2) : '0.00';

            const riskModeText = state.settings.riskMode === 'percentage' 
                ? `${state.settings.riskPercentage}% do Capital` 
                : `Mão Fixa de ${formatCurrency(state.settings.fixedUnitValue)} (Unidade)`;

            const prompt = `Atue como um Consultor de Risco e Gestão de Banca para traders. Analise o estado atual desta banca e forneça uma análise concisa e profissional, em português, com 3 a 5 pontos focais (bullet points).
            
            **Dados da Banca:**
            - Banca Inicial (Referência): ${formatCurrency(state.settings.initialBankroll)}
            - Banca Atual: ${formatCurrency(state.metrics.currentBankroll)}
            - **Modo de Risco:** ${riskModeText}
            - Risco Máximo por Ciclo (Total): ${formatCurrency(state.metrics.maxRiskTotal)}
            - Valor da Unidade (Entrada Padrão): ${formatCurrency(state.metrics.unitStake)}
            - Payout: ${state.settings.returnPercentage}%
            - Stop Loss: ${state.settings.stopLossPct}% (${formatCurrency(state.metrics.stopLossTarget)})
            - Stop Win: ${state.settings.stopWinPct}% (${formatCurrency(state.metrics.stopWinTarget)})
            - Distância até Stop Loss: ${formatCurrency(state.metrics.stopLossDistance)}
            - Vitórias (W): ${state.metrics.winCount}
            - Derrotas (L): ${state.metrics.lossCount}
            - Perdas Consecutivas: ${state.metrics.consecutiveLosses}
            - Taxa de Acerto (Win Rate): ${winRate}%

            Com base nestes dados, o que o trader deve considerar para a sua próxima sessão? Foco em risco, psicologia e adesão ao plano. Formate a resposta como texto simples, iniciando diretamente com a análise.`;

            // Configurações da API
            const apiKey = ""; // A chave é injetada no ambiente
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
            
            const payload = {
                contents: [{ parts: [{ text: prompt }] }],
                systemInstruction: {
                    parts: [{ text: "Você é um consultor financeiro especialista em gestão de risco e banca de trading. Seu objetivo é fornecer análises concisas, profissionais e em português, focando em disciplina e matemática." }]
                },
                // Não usar ferramentas de busca para manter o foco nos dados fornecidos
            };

            let analysisText = "Não foi possível gerar a análise. Tente novamente mais tarde.";
            let attempt = 0;
            const maxRetries = 3;
            const baseDelay = 1000;

            for (attempt = 0; attempt < maxRetries; attempt++) {
                try {
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        throw new Error(`HTTP error! status: ${response.status}`);
                    }

                    const result = await response.json();
                    const candidate = result.candidates?.[0];

                    if (candidate && candidate.content?.parts?.[0]?.text) {
                        analysisText = candidate.content.parts[0].text;
                        break; // Sucesso, sai do loop
                    }

                } catch (error) {
                    console.error(`Tentativa ${attempt + 1} falhou:`, error);
                    if (attempt < maxRetries - 1) {
                        // Implementa espera exponencial
                        const delay = baseDelay * Math.pow(2, attempt);
                        await new Promise(res => setTimeout(res, delay));
                    }
                }
            }

            outputEl.innerHTML = `<div class="prose dark:prose-invert max-w-none text-sm">${analysisText.replace(/\n/g, '<br>')}</div>`;

            btn.classList.remove('llm-loading');
            llmText.textContent = initialText;
        };


        // --- Funções de Renderização (UI) ---

        /**
         * Inicializa o gráfico Chart.js.
         */
        function initChart() {
            const ctx = document.getElementById('bankrollChart').getContext('2d');
            const data = {
                labels: ['Início'],
                datasets: [{
                    label: 'Saldo da Banca',
                    data: [state.settings.initialBankroll],
                    borderColor: '#10b981', // Esmeralda 500
                    backgroundColor: 'rgba(16, 185, 129, 0.1)',
                    tension: 0.4,
                    fill: true,
                    pointRadius: 4,
                    pointHoverRadius: 6,
                }]
            };

            bankrollChart = new Chart(ctx, {
                type: 'line',
                data: data,
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: {
                                color: (document.body.classList.contains('dark') ? '#4b5563' : 'rgba(0,0,0,0.1)'),
                            },
                            ticks: {
                                color: (document.body.classList.contains('dark') ? '#ffffff' : '#4b5563'),
                                callback: function(value) {
                                    return formatCurrency(value);
                                }
                            }
                        },
                        x: {
                            grid: {
                                color: (document.body.classList.contains('dark') ? '#4b5563' : 'rgba(0,0,0,0.1)'),
                            },
                            ticks: {
                                color: (document.body.classList.contains('dark') ? '#ffffff' : '#4b5563'),
                            }
                        }
                    },
                    plugins: {
                        legend: {
                            labels: {
                                color: (document.body.classList.contains('dark') ? '#ffffff' : '#4b5563'),
                            }
                        },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed.y !== null) {
                                        label += formatCurrency(context.parsed.y);
                                    }
                                    return label;
                                }
                            }
                        }
                    }
                }
            });
        }

        /**
         * Atualiza os dados do gráfico.
         */
        function updateChart() {
            if (!bankrollChart) return;
            
            const labels = ['Início', ...state.transactions.map((_, index) => `Op. ${index + 1}`)];
            const data = [
                state.settings.initialBankroll,
                ...state.transactions.map(t => t.bankrollAfter)
            ];
            
            bankrollChart.data.labels = labels;
            bankrollChart.data.datasets[0].data = data;
            
            // Força a atualização de cores se o tema mudou
            const isDark = document.body.classList.contains('dark');
            bankrollChart.options.scales.y.grid.color = isDark ? '#4b5563' : 'rgba(0,0,0,0.1)';
            bankrollChart.options.scales.x.grid.color = isDark ? '#4b5563' : 'rgba(0,0,0,0.1)';
            bankrollChart.options.scales.y.ticks.color = isDark ? '#ffffff' : '#4b5563';
            bankrollChart.options.scales.x.ticks.color = isDark ? '#ffffff' : '#4b5563';
            bankrollChart.options.plugins.legend.labels.color = isDark ? '#ffffff' : '#4b5563';

            bankrollChart.update();
        }

        /**
         * Renderiza todos os elementos da UI com base no estado atualizado.
         */
        function renderUI() {
            const { settings, metrics } = state;
            const initialBankrollInputEl = document.getElementById('initialBankrollInput');
            const fixedUnitValueInputEl = document.getElementById('fixedUnitValueInput');

            // 1. Configurações de Input
            
            // CRÍTICO: Banca Inicial: Só sobrescrevemos o valor se o campo NÃO estiver focado.
            if (document.activeElement !== initialBankrollInputEl) {
                 initialBankrollInputEl.value = settings.initialBankroll > 0 
                    ? new Intl.NumberFormat('pt-BR', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(settings.initialBankroll)
                    : '';
            }
            
            // CRÍTICO: Mão Fixa: Só sobrescrevemos o valor se o campo NÃO estiver focado.
            if (document.activeElement !== fixedUnitValueInputEl) {
                 fixedUnitValueInputEl.value = settings.fixedUnitValue > 0
                    ? new Intl.NumberFormat('pt-BR', { minimumFractionDigits: 2, maximumFractionDigits: 2 }).format(settings.fixedUnitValue)
                    : '';
            }

            // Para inputs de porcentagem, exibe o valor numérico
            document.getElementById('riskPercentageInput').value = settings.riskPercentage || '';
            document.getElementById('returnPercentageInput').value = settings.returnPercentage || '';
            document.getElementById('stopLossPctInput').value = settings.stopLossPct || '';
            document.getElementById('stopWinPctInput').value = settings.stopWinPct || '';
            document.getElementById('currencyInput').value = settings.currency;
            
            // Atualiza o símbolo da moeda nos inputs
            const fixedUnitCurrencyEl = document.getElementById('fixedUnitCurrency');
            if(fixedUnitCurrencyEl) fixedUnitCurrencyEl.querySelector('span').textContent = settings.currencySymbol;

            // Altera a visibilidade dos grupos de risco e estilo dos botões
            window.toggleRiskInputs(settings.riskMode);


            // 2. Display de Métricas
            document.getElementById('currentBankrollDisplay').textContent = formatCurrency(metrics.currentBankroll);
            document.getElementById('maxRiskTotalDisplay').textContent = formatCurrency(metrics.maxRiskTotal);
            document.getElementById('unitStakeDisplay').textContent = formatCurrency(metrics.unitStake);
            
            document.getElementById('winCountDisplay').textContent = metrics.winCount;
            document.getElementById('lossCountDisplay').textContent = metrics.lossCount;
            
            const totalOps = metrics.winCount + metrics.lossCount;
            const winRate = totalOps > 0 ? (metrics.winCount / totalOps * 100).toFixed(2) : '0.00';
            document.getElementById('winRateDisplay').textContent = `${winRate}%`;

            // 3. Labels Dinâmicos (Risco Máximo e Unidade)
            const maxRiskLabel = document.getElementById('maxRiskLabel');
            const unitStakeLabel = document.getElementById('unitStakeLabel');
            
            if (settings.riskMode === 'percentage') {
                maxRiskLabel.textContent = `Risco Máximo (${settings.riskPercentage}%)`;
                unitStakeLabel.textContent = `Entrada Unidade (Risco Máx/3)`;
            } else { // fixed
                 maxRiskLabel.textContent = `Risco Máximo (3x Unidade)`;
                 unitStakeLabel.textContent = `Entrada Unidade (Mão Fixa)`;
            }

            // 4. Stops
            const slText = metrics.stopLossDistance <= 0 ? formatCurrency(0) : formatCurrency(metrics.stopLossDistance);
            const swText = metrics.stopWinDistance <= 0 ? formatCurrency(0) : formatCurrency(metrics.stopWinDistance);
            
            document.getElementById('stopLossDistanceLabel').textContent = `Falta para Stop Loss (${settings.stopLossPct || 0}%)`;
            document.getElementById('stopLossDistanceDisplay').textContent = slText;
            document.getElementById('stopLossDistanceDisplay').classList.toggle('text-red-700', metrics.stopLossDistance >= 0);
            document.getElementById('stopLossDistanceDisplay').classList.toggle('text-green-600', metrics.stopLossDistance < 0); // Já atingido

            document.getElementById('stopWinDistanceLabel').textContent = `Falta para Stop Win (${settings.stopWinPct || 0}%)`;
            document.getElementById('stopWinDistanceDisplay').textContent = swText;
            document.getElementById('stopWinDistanceDisplay').classList.toggle('text-green-700', metrics.stopWinDistance >= 0);
            document.getElementById('stopWinDistanceDisplay').classList.toggle('text-red-600', metrics.stopWinDistance < 0); // Já atingido
            
            // 5. Próximo Investimento Sugerido (Gale/Sequência)
            let nextGaleText = '';
            if (metrics.consecutiveLosses === 0) {
                nextGaleText = `Unidade Padrão (${formatCurrency(metrics.unitStake)})`;
            } else if (metrics.consecutiveLosses === 1) {
                nextGaleText = `GALE 1 (${formatCurrency(metrics.nextGaleStake)}) - Recupere L1`;
            } else if (metrics.consecutiveLosses === 2) {
                nextGaleText = `GALE 2 (${formatCurrency(metrics.nextGaleStake)}) - Recupere L2`;
            } else {
                nextGaleText = `MÁXIMO ATINGIDO. PARE.`;
            }
            document.getElementById('nextGaleDisplay').textContent = nextGaleText;
            
            // 6. Botões de Ação Rápida (Unidade e Gale)
            const unitStake = metrics.unitStake;
            const payout = settings.returnPercentage / 100;

            const isReady = settings.initialBankroll > 0 && payout > 0 && (
                settings.riskMode === 'percentage' && settings.riskPercentage > 0 ||
                settings.riskMode === 'fixed' && settings.fixedUnitValue > 0
            );
            
            const renderButtonContent = (stake, level, isWin) => {
                if (!isReady) { 
                    if (settings.initialBankroll <= 0) {
                        return `<div class="font-bold">Banca Inicial Requerida</div><div class="text-sm">Defina um valor > 0.</div>`;
                    }
                    if (payout <= 0) {
                        return `<div class="font-bold">Pay-out Requerido</div><div class="text-sm">Defina Retorno da Operação > 0%.</div>`;
                    }
                    if (settings.riskMode === 'percentage' && settings.riskPercentage <= 0) {
                        return `<div class="font-bold">Risco % Requerido</div><div class="text-sm">Defina Risco Máximo > 0%.</div>`;
                    }
                     if (settings.riskMode === 'fixed' && settings.fixedUnitValue <= 0) {
                        return `<div class="font-bold">Unidade Fixa Requerida</div><div class="text-sm">Defina Valor da Unidade > 0.</div>`;
                    }
                }

                if (isWin) {
                    // Lucro Líquido = Stake x Pay-out
                    const netProfit = stake * payout;
                    return `
                        <div class="font-bold">${level} (W)</div>
                        <div class="text-sm">Stake: ${formatCurrency(stake)} &rarr; Lucro Líquido: ${formatCurrency(netProfit)}</div>
                    `;
                } else {
                    return `
                        <div class="font-bold">${level} (L)</div>
                        <div class="text-sm">Perda: ${formatCurrency(stake)}</div>
                    `;
                }
            };
            
            // UNIDADE PADRÃO
            document.getElementById('btnUnidadeWin').innerHTML = renderButtonContent(unitStake, 'Vitória Padrão', true);
            document.getElementById('btnUnidadeLoss').innerHTML = renderButtonContent(unitStake, 'Derrota Padrão', false);
            
            // GALE 1
            const stakeGale1 = calculateGaleStake(unitStake, payout, unitStake);
            document.getElementById('btnGale1Win').innerHTML = renderButtonContent(stakeGale1, 'GALE 1', true);
            document.getElementById('btnGale1Loss').innerHTML = renderButtonContent(stakeGale1, 'GALE 1', false);

            // GALE 2
            const loss0 = unitStake;
            const stake1 = calculateGaleStake(unitStake, payout, loss0);
            const loss1 = stake1;
            const totalLoss = loss0 + loss1;
            const stakeGale2 = calculateGaleStake(unitStake, payout, totalLoss);
            
            document.getElementById('btnGale2Win').innerHTML = renderButtonContent(stakeGale2, 'GALE 2', true);
            document.getElementById('btnGale2Loss').innerHTML = renderButtonContent(stakeGale2, 'GALE 2', false);
            
            // Lógica de Ativação/Desativação de Botões
            document.querySelectorAll('#unidadePadrãoSection button, #galeSection button').forEach(btn => btn.disabled = !isReady);

            if (isReady) {
                // Desativa botões Gale se a sequência for inadequada
                document.querySelectorAll('#galeSection button').forEach(btn => btn.disabled = false);
                if (metrics.consecutiveLosses === 0) {
                    document.getElementById('btnGale1Win').disabled = true;
                    document.getElementById('btnGale1Loss').disabled = true;
                    document.getElementById('btnGale2Win').disabled = true;
                    document.getElementById('btnGale2Loss').disabled = true;
                } else if (metrics.consecutiveLosses === 1) {
                    document.getElementById('btnGale2Win').disabled = true;
                    document.getElementById('btnGale2Loss').disabled = true;
                } else if (metrics.consecutiveLosses >= 3) {
                    // Desativa todos, exceto Unidade Padrão, após GALE 2
                    document.querySelectorAll('#galeSection button').forEach(btn => btn.disabled = true);
                }
            }
            
            // 7. Histórico de Transações
            const tableBody = document.getElementById('transactionsTableBody');
            tableBody.innerHTML = '';

            if (state.transactions.length === 0) {
                 tableBody.innerHTML = `
                    <tr>
                        <td colspan="5" class="px-6 py-4 whitespace-nowrap text-sm text-gray-500 text-center">Nenhuma transação registada ainda.</td>
                    </tr>
                 `;
            } else {
                state.transactions.slice().reverse().forEach(t => { // Reverte para mostrar o mais recente primeiro
                    const date = new Date(t.timestamp).toLocaleDateString('pt-BR', {
                        hour: '2-digit', minute: '2-digit'
                    });
                    const valueClass = t.value > 0 ? 'text-green-600 font-medium' : 'text-red-600 font-medium';
                    
                    tableBody.innerHTML += `
                        <tr class="hover:bg-gray-50 dark:hover:bg-gray-700">
                            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">${date}</td>
                            <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-800 dark:text-gray-200">${t.description}</td>
                            <td class="px-6 py-4 whitespace-nowrap text-sm text-right ${valueClass}">${formatCurrency(t.value)}</td>
                            <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900 dark:text-gray-100">${formatCurrency(t.bankrollAfter)}</td>
                            <td class="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                                <button onclick="window.deleteTransaction('${t.id}')" class="text-red-500 hover:text-red-700 transition duration-150">
                                    Excluir
                                </button>
                            </td>
                        </tr>
                    `;
                });
            }

            // 8. Atualizar Gráfico
            updateChart();
            
            // 9. Verificar Stops
            checkStopLimits(metrics.currentBankroll);
        }

        /**
         * Função unificada para recalcular, renderizar a UI e salvar no Firestore.
         * @param {boolean} shouldSave Indica se o estado deve ser salvo no Firestore.
         */
        function updateAll(shouldSave) {
            calculateMetrics();
            renderUI();
            if (shouldSave) {
                saveState();
            }
        }

        /**
         * Função de inicialização da aplicação.
         */
        function initApp() {
            // 1. Inicializa o Firebase
            initFirebase();
            
            // 2. Inicializa o Dark Mode
            const isDark = localStorage.getItem('darkMode') === 'true';
            if (isDark) {
                document.body.classList.add('dark');
                document.getElementById('darkModeToggle').checked = true;
            }

            // 3. Inicializa o Chart.js (com dados iniciais)
            initChart();
            
            // 4. A primeira renderização completa será acionada pelo listener do Firestore.
        }

        // --- Inicia a aplicação no carregamento da página ---
        window.onload = initApp;

    </script>
</body>
</html>
