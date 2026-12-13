<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>СШОР имени Н. Г. Толкачёва</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Шапка сайта -->
  <header class="shapka">
    <span>Гимнастика</span>
    <a href="page2.html">Далее &raquo;</a>
  </header>

  <main>
    <p class="podpis">Учебный проект, не официальный сайт школы</p>

    <h1>СШОР по спортивной гимнастике имени Н. Г. Толкачёва</h1>

    <p>Наша школа находится во Владимире.</p>

    <h2>О школе</h2>
    <div class="kartochka">
      <p>
        Школа открылась 1 сентября 1961 года. Тогда в ней работали
        пять тренеров, а занятия проходили в школьных спортзалах.
        С 1965 года школой руководил Николай Григорьевич Толкачёв —
        фронтовик и тренер. В 1991 году школе присвоили его имя.
      </p>
    </div>

    <h2>В цифрах</h2>
    <div class="kartochka">
      <p>Год основания: 1961</p>
      <p>Олимпийские награды: 26</p>
      <p>Заслуженные тренеры: 12</p>
      <p>Приём детей: с 6 лет</p>
    </div>

    <h2>Наш девиз</h2>
    <div class="kartochka deviz">
      <p>Сила, точность, красота</p>
    </div>

    <a class="knopka" href="page2.html">Наши олимпийцы &rarr;</a>
  </main>

  <footer>Учебный проект. Это не официальный сайт школы.</footer>

</body>
</html>
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Чемпионы — СШОР имени Н. Г. Толкачёва</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header class="shapka">
    <span>Гимнастика</span>
    <a href="index.html">&laquo; Назад</a>
  </header>

  <main>
    <h1>Наши олимпийцы</h1>
    <div class="kartochka">
      <p>
        За годы работы школа воспитала много известных гимнастов.
        Здесь можно рассказать о каждом чемпионе: имя, год рождения,
        самые важные победы.
      </p>
    </div>

    <!-- Пример карточки чемпиона: замените текст на свой -->
    <div class="kartochka">
      <h2>Пример: Имя Фамилия</h2>
      <p>Год рождения: 0000</p>
      <p>Главные победы: олимпиада, чемпионат мира.</p>
    </div>

    <a class="knopka" href="index.html">&laquo; На главную</a>
  </main>

  <footer>Учебный проект. Это не официальный сайт школы.</footer>

</body>
</html>
/* Общие настройки страницы */
body {
  font-family: Arial, sans-serif;
  color: #222222;
  background-color: #f5f5f7;
  margin: 0;
}

/* Шапка сайта */
.shapka {
  background-color: #ffffff;
  padding: 15px;
  display: flex;              /* элементы в строку */
  justify-content: space-between; /* по краям */
}

.shapka a {
  color: #007aff;             /* синяя ссылка */
  text-decoration: none;
}

/* Основная часть */
main {
  padding: 20px;
  max-width: 600px;           /* чтобы текст не был слишком широким */
  margin: 0 auto;             /* по центру экрана */
}

h1 {
  text-align: center;
  font-size: 24px;
}

h2 {
  margin-top: 25px;
}

.podpis {
  text-align: center;
  color: #8e8e93;
  font-size: 13px;
}

/* Белая карточка с текстом */
.kartochka {
  background-color: #ffffff;
  border-radius: 12px;        /* скруглённые углы */
  padding: 15px;
  margin-bottom: 10px;
}

.deviz p {
  text-align: center;
  font-weight: bold;
  font-size: 18px;
}
