<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carta Estilizada</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #f0f0f0;
            font-family: Arial, sans-serif;
            margin: 0;
            overflow: hidden; /* Para evitar scroll durante a animação */
        }

        .envelope {
            width: 300px;
            height: 200px;
            background-color: #fff;
            border: 2px solid #ccc;
            position: relative;
            cursor: pointer;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            transition: transform 0.5s;
        }

        .envelope::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 50%;
            background-color: #e0e0e0;
            clip-path: polygon(0 0, 100% 0, 50% 50%);
            transition: transform 0.5s;
        }

        .envelope.open {
            transform: rotateX(180deg);
        }

        .envelope.open::before {
            transform: translateY(-100%);
        }

        .letter {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 250px;
            height: 150px;
            background-color: #fff;
            padding: 20px;
            box-sizing: border-box;
            text-align: center;
            font-size: 18px;
            display: none;
            border: 1px solid #ccc;
        }

        .letter.show {
            display: block;
        }

        .emoji {
            position: absolute;
            font-size: 24px;
            animation: fall 3s linear infinite;
            pointer-events: none;
        }

        @keyframes fall {
            0% {
                top: -50px;
                opacity: 1;
            }
            100% {
                top: 100vh;
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="envelope" id="envelope">
        <div class="letter" id="letter">
            Vá tomar banho seboso!
        </div>
    </div>

    <script>
        const envelope = document.getElementById('envelope');
        const letter = document.getElementById('letter');

        envelope.addEventListener('click', () => {
            envelope.classList.add('open');
            letter.classList.add('show');

            // Após abrir, liberar emojis
            setTimeout(() => {
                for (let i = 0; i < 50; i++) { // Número de emojis
                    const emoji = document.createElement('span');
                    emoji.textContent = '☠';
                    emoji.classList.add('emoji');
                    emoji.style.left = Math.random() * 100 + 'vw'; // Posição horizontal aleatória
                    emoji.style.animationDelay = Math.random() * 2 + 's'; // Delay aleatório
                    document.body.appendChild(emoji);

                    // Remover emoji após animação
                    setTimeout(() => {
                        emoji.remove();
                    }, 3000);
                }
            }, 500); // Delay para coincidir com a abertura
        });
    </script>
</body>
</html>
