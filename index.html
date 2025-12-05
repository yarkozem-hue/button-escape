<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Тест на Миттєву Реакцію: Спіймати Втікача</title>
    <!-- Підключення Tailwind CSS для швидкої та стильної розмітки -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Використовуємо шрифт Inter для кращої типографіки -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8; /* Світло-сірий фон */
        }
        /* ВАЖЛИВО: Прибрано CSS transition для миттєвого (менше 1мс) переміщення */
        #catch-button {
            /* Переміщення відбувається за рахунок прямої зміни left/top в JS, без плавності */
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-4">

    <!-- Головний контейнер гри (ЗБІЛЬШЕНА ШИРИНА: max-w-lg) -->
    <div id="game-container" class="bg-white p-6 md:p-10 rounded-xl shadow-2xl w-full max-w-lg border-b-4 border-purple-500 transition-all duration-300">

        <h1 class="text-3xl font-bold text-center text-gray-800 mb-6">🎯 Тест на Реакцію: Один Клік!</h1>

        <!-- Блок Статистики -->
        <div class="flex justify-center items-center text-lg mb-6 p-3 bg-indigo-100 rounded-lg shadow-inner">
            <span class="font-semibold text-indigo-800">Спроба: <span id="score" class="font-extrabold text-2xl text-purple-600">0</span></span>
        </div>

        <!-- Повідомлення про початок/завершення гри -->
        <div id="message-box" class="text-center p-4 mb-4 rounded-lg bg-yellow-100 text-yellow-800 hidden">
            Натисніть "Старт", щоб розпочати!
        </div>

        <!-- Ігрове поле - тут буде рухатися кнопка (ЗБІЛЬШЕНА ВИСОТА: h-[400px]) -->
        <div id="game-area" class="relative w-full h-[400px] bg-gray-200 rounded-xl overflow-hidden mb-6 border-4 border-gray-300">
            <!-- Кнопка, яку потрібно ловити. Зменшено розмір до w-4 h-4 -->
            <button id="catch-button" class="absolute w-4 h-4 bg-purple-600 text-white font-bold rounded-full shadow-lg transform active:scale-90 focus:outline-none focus:ring-4 focus:ring-purple-300" style="left: 50%; top: 50%;" title="Спробуй мене спіймати!">
            </button>
        </div>

        <!-- Кнопка управління грою. Тепер вона перемикається між "Старт" і "Скидання" -->
        <button id="start-button" class="w-full py-3 bg-purple-600 hover:bg-purple-700 text-white text-xl font-bold rounded-lg shadow-lg transition duration-300 transform hover:scale-[1.01]">
            Старт Гри
        </button>

    </div>

    <script>
        // Глобальні змінні
        const catchButton = document.getElementById('catch-button');
        const gameArea = document.getElementById('game-area');
        const scoreDisplay = document.getElementById('score');
        const startButton = document.getElementById('start-button');
        const messageBox = document.getElementById('message-box');

        let isGameActive = false;

        // ДИСТАНЦІЯ ВТЕЧІ: Збільшена для максимальної складності
        const FLEE_DISTANCE = 250; 
        // БЕЗПЕЧНИЙ ВІДСТУП: Кнопка не зможе встати ближче, ніж 50px до краю
        const SAFE_PADDING = 50;
        
        /**
         * Генерує випадкові безпечні координати в межах ігрового поля.
         * @param {number} maxX - Максимальна x-координата.
         * @param {number} maxY - Максимальна y-координата.
         * @returns {{x: number, y: number}}
         */
        function getRandomSafePosition(maxX, maxY) {
            const safeMinX = SAFE_PADDING;
            const safeMinY = SAFE_PADDING;
            const safeMaxX = maxX - SAFE_PADDING;
            const safeMaxY = maxY - SAFE_PADDING;
            
            const randomX = Math.random() * (safeMaxX - safeMinX) + safeMinX;
            const randomY = Math.random() * (safeMaxY - safeMinY) + safeMinY;
            return { x: randomX, y: randomY };
        }

        /**
         * Переміщує кнопку у нову позицію, втікаючи від курсора.
         * @param {MouseEvent | null} event - Подія миші (завжди передається при mouseover).
         */
        function moveButton(event = null) {
            if (!isGameActive) return;

            const areaRect = gameArea.getBoundingClientRect();
            const buttonSize = catchButton.clientWidth;

            // Максимальні координати для розміщення кнопки (верхній лівий кут)
            const maxX = areaRect.width - buttonSize;
            const maxY = areaRect.height - buttonSize;

            // Безпечні межі для запобігання застряганню в кутах
            const safeMinX = SAFE_PADDING;
            const safeMinY = SAFE_PADDING;
            const safeMaxX = maxX - SAFE_PADDING;
            const safeMaxY = maxY - SAFE_PADDING;

            let newX, newY;
            const oldX = catchButton.offsetLeft;
            const oldY = catchButton.offsetTop;


            if (event) {
                // --- Логіка ВТЕЧІ (телепортації) ---
                
                // Центр кнопки відносно game-area
                const buttonX = oldX + buttonSize / 2;
                const buttonY = oldY + buttonSize / 2;

                // Курсор відносно game-area
                const cursorX = event.clientX - areaRect.left;
                const cursorY = event.clientY - areaRect.top;

                // Вектор від курсора до центру кнопки
                const dX = buttonX - cursorX;
                const dY = buttonY - cursorY;

                // Відстань між курсором і центром 
                const distance = Math.sqrt(dX * dX + dY * dY) || 1; 

                // Нормалізація вектора
                const normDX = dX / distance;
                const normDY = dY / distance;

                // Нова цільова позиція (центр)
                const targetX = buttonX + normDX * FLEE_DISTANCE;
                const targetY = buttonY + normDY * FLEE_DISTANCE;
                
                // Переведення цільової позиції в координати верхнього лівого кута кнопки
                let clampedX = targetX - buttonSize / 2;
                let clampedY = targetY - buttonSize / 2;
                
                // Обмеження позиції БЕЗПЕЧНИМИ межами ігрового поля
                clampedX = Math.max(safeMinX, Math.min(clampedX, safeMaxX));
                clampedY = Math.max(safeMinY, Math.min(clampedY, safeMaxY));
                
                
                // --- ЛОГІКА ЗАПОБІГАННЯ ЗАСТРЯГАННЮ ---
                // Якщо після спроби втечі позиція не змінилася (вона була притиснута до стіни),
                // примусово переміщуємо її у випадкове місце.
                if (clampedX === oldX && clampedY === oldY) {
                    const randomPos = getRandomSafePosition(maxX, maxY);
                    newX = randomPos.x;
                    newY = randomPos.y;
                } else {
                    newX = clampedX;
                    newY = clampedY;
                }
                
            } else {
                // --- Логіка РАНДОМНОГО розміщення (для старту та кліку) ---
                const randomPos = getRandomSafePosition(maxX, maxY);
                newX = randomPos.x;
                newY = randomPos.y;
            }

            // Застосовуємо стилі для миттєвого переміщення
            catchButton.style.left = `${newX}px`;
            catchButton.style.top = `${newY}px`;
        }

        /**
         * Обробник кліку по кнопці. Означає ПЕРЕМОГУ.
         */
        function handleCatch() {
            if (isGameActive) {
                scoreDisplay.textContent = 1; // Рахунок 1 = Перемога

                // Візуальний ефект успішного кліку (зелене підсвічування)
                catchButton.classList.remove('bg-purple-600');
                catchButton.classList.add('bg-green-500');
                
                // Перемога! Завершуємо гру.
                endGame('win');
            }
        }
        
        /**
         * Обробник наведення курсору на кнопку (вона миттєво втікає).
         */
        function handleFlee(event) {
            if (isGameActive) {
                // Миттєве переміщення
                moveButton(event);
            }
        }


        /**
         * Перемикач: Старт або Скидання гри.
         */
        function handleStartReset() {
            if (isGameActive) {
                endGame('reset'); // Якщо натиснуто під час гри, це скидання
            } else {
                startGame();
            }
        }

        /**
         * Починає гру.
         */
        function startGame() {
            // Скидання
            scoreDisplay.textContent = 0;
            isGameActive = true;

            // Налаштування UI
            startButton.textContent = "Скидання Гри";
            catchButton.style.visibility = 'visible';
            messageBox.classList.add('hidden');
            document.getElementById('game-container').classList.remove('border-red-500', 'border-green-500', 'border-yellow-500');
            document.getElementById('game-container').classList.add('border-purple-500');


            // Початкове розміщення кнопки
            moveButton();
        }

        /**
         * Завершує гру і виводить результат.
         */
        function endGame(reason) {
            isGameActive = false;
            catchButton.style.visibility = 'hidden';
            
            // Затримка, щоб показати зелене підсвічування кліку перед скиданням
            setTimeout(() => {
                catchButton.classList.remove('bg-green-500');
                catchButton.classList.add('bg-purple-600');
            }, 500);


            // Налаштування UI
            startButton.textContent = "Старт Гри";

            let finalMessage;
            
            // Видаляємо всі колірні класи для повідомлень перед додаванням нового
            messageBox.classList.remove('bg-red-100', 'text-red-800', 'bg-yellow-100', 'text-yellow-800', 'bg-green-100', 'text-green-800');
            document.getElementById('game-container').classList.remove('border-purple-500', 'border-red-500', 'border-green-500');


            if (reason === 'win') {
                finalMessage = "🎉 ПЕРЕМОГА! Вам вдалося спіймати невловиму кнопку!";
                messageBox.classList.add('bg-green-100', 'text-green-800');
                document.getElementById('game-container').classList.add('border-green-500');
            } else if (reason === 'reset') {
                finalMessage = "Гру скинуто. Спіймайте кнопку, щоб виграти!";
                messageBox.classList.add('bg-yellow-100', 'text-yellow-800');
                document.getElementById('game-container').classList.add('border-purple-500');
            }

            messageBox.textContent = finalMessage;
            messageBox.classList.remove('hidden');
        }

        // --- Ініціалізація та обробники подій ---

        // Обробник кліку на кнопку "Злови мене" (для нарахування очок)
        catchButton.addEventListener('click', handleCatch);

        // Обробник наведення курсору (для "втечі" кнопки)
        catchButton.addEventListener('mouseover', handleFlee);

        // Обробник кліку на кнопку "Старт/Скидання"
        startButton.addEventListener('click', handleStartReset);

        // Початкове повідомлення при завантаженні
        window.onload = function() {
            catchButton.style.visibility = 'hidden'; // Сховати кнопку на старті
            messageBox.textContent = "Натисніть 'Старт Гри', щоб почати! Спіймайте крихітну кнопку одним кліком, перш ніж вона телепортується.";
            messageBox.classList.remove('hidden');
        };
    </script>
</body>
</html>