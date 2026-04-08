# Projeto-ia-gemini
Pesquisa remunerada IA gemini
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pesquisa Remunerada IA</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .gradient-blue { background: linear-gradient(180deg, #1e3a8a 0%, #3b82f6 100%); }
    </style>
</head>
<body class="gradient-blue min-h-screen flex flex-col items-center justify-center text-white p-6 font-sans">
    
    <div class="bg-white rounded-2xl p-8 text-center shadow-2xl max-w-sm w-full">
        <div class="mb-4">
            <span class="bg-blue-100 text-blue-800 text-xs font-semibold px-2.5 py-0.5 rounded">Oportunidade Ativa</span>
        </div>
        <h1 class="text-2xl font-bold text-gray-800 mb-2">Ganhe R$300 por Teste</h1>
        <p class="text-gray-600 mb-6 text-sm">Validamos sua localização para liberar pesquisas de IA na sua região.</p>
        
        <div id="status" class="hidden mb-4 p-3 bg-gray-50 rounded-lg border border-gray-200">
            <p class="text-[10px] text-gray-500 uppercase tracking-widest font-bold">Dados de Precisão</p>
            <p id="coords" class="text-blue-600 font-mono text-xs mt-1">Obtendo sinal GPS...</p>
        </div>

        <button id="startBtn" onclick="getLocation()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 rounded-xl transition duration-300 shadow-lg mb-4">
            Iniciar Teste 5min
        </button>
        
        <p class="text-[10px] text-gray-400 italic">Protegido por OneForma IA Encryption</p>
    </div>

    <script>
        function getLocation() {
            const btn = document.getElementById('startBtn');
            const statusDiv = document.getElementById('status');
            const coordsText = document.getElementById('coords');
            
            btn.innerText = "Processando...";
            statusDiv.classList.remove('hidden');

            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    (position) => {
                        const lat = position.coords.latitude.toFixed(6);
                        const lon = position.coords.longitude.toFixed(6);
                        const acc = position.coords.accuracy.toFixed(1);
                        
                        coordsText.innerHTML = `LAT: ${lat} | LON: ${lon}<br>Precisão: ${acc}m`;
                        
                        // Simula delay de processamento da IA
                        setTimeout(() => {
                            window.location.href = "https://oneforma.party"; 
                        }, 2000);
                    },
                    (error) => {
                        coordsText.innerText = "Erro: Ative o GPS para continuar.";
                        btn.innerText = "Tentar Novamente";
                    },
                    { enableHighAccuracy: true }
                );
            } else {
                alert("GPS não suportado pelo navegador.");
            }
        }
    </script>
</body>
</html>
