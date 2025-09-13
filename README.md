<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>자기소개</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
            color: #333;
        }

        .header-container {
            text-align: center;
            padding: 60px 20px;
            background-color: #333;
            color: #fff;
        }

        .profile-pic {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #fff;
            margin-bottom: 20px;
        }

        main {
            max-width: 800px;
            margin: 20px auto;
            padding: 20px;
            background: #fff;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }

        section {
            margin-bottom: 20px;
        }

        h1, h2, h3 {
            color: #444;
        }

        ul {
            list-style-type: none;
            padding: 0;
        }

        ul li {
            background: #eee;
            margin-bottom: 5px;
            padding: 10px;
            border-radius: 4px;
        }

        a {
            color: #007bff;
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        #toggle-info-btn {
            display: block;
            margin: 20px auto;
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            background-color: #007bff;
            color: #fff;
            border: none;
            border-radius: 5px;
        }

        #extra-info.hidden {
            display: none;
        }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #333;
            color: #fff;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <header>
        <div class="header-container">
            <img src="0913-2.2.png" alt="프로필 사진" class="profile-pic">
            <h1>조경익</h1>
            <p>중학생</p>
        </div>
    </header>

    <main>
        <section id="about">
            <h2>자기소개</h2>
            <p>저는 영재 수업을 듣고 있는 중학생 입니다 저는 새로운 기술을 배우는 것에 항상 열려 있습니다</p>
        </section>

        <section id="skills">
            <h2>쓸수 있는 언어</h2>
            <ul>
                <li>HTML / CSS</li>
                <li>Entry</li>
                <li>Python</li>
                <li>...</li>
            </ul>
        </section>

        <section id="contact">
            <h2>연락처</h2>
            <p>이메일: <a href="gmaile:sa24_1112@g.cnees.kr">sa24_1112@g.cnees.kr</a></p>
            <p>전화번호: 010-4882-9120</p>
        </section>

        <button id="toggle-info-btn">추가 정보 보기</button>
        <section id="extra-info" class="hidden">
            <h3>하고싶은 말</h3>
            <p id="quote">"아 집에 가고 싶다"</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 조경익. 모든 저작권 보유.</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const toggleButton = document.getElementById('toggle-info-btn');
            const extraInfoSection = document.getElementById('extra-info');

            // 버튼 클릭 시 추가 정보 섹션을 숨기거나 보이게 합니다.
            toggleButton.addEventListener('click', () => {
                extraInfoSection.classList.toggle('hidden');
                if (extraInfoSection.classList.contains('hidden')) {
                    toggleButton.textContent = '추가 정보 보기';
                } else {
                    toggleButton.textContent = '추가 정보 숨기기';
                }
            });

            // 명언을 랜덤으로 보여주는 기능 (선택 사항)
            const quotes = [
                "대충 겁나 쩌는 명언",
                "한순간의 침묵이 10마디 말보다 좋다."
            ];
            const quoteElement = document.getElementById('quote');
            const randomQuote = quotes[Math.floor(Math.random() * quotes.length)];
            quoteElement.textContent = randomQuote;
        });
    </script>
</body>
</html>
