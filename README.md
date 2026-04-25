<?php
session_start();

function loadData() {
    $file = "data.json";

    // если файла нет — создаём
    if (!file_exists($file)) {

        $default = [
            "stan" => [],
            "total" => [],
            "line" => [],
            "norma" => 0
        ];

        file_put_contents($file, json_encode($default, JSON_PRETTY_PRINT), LOCK_EX);

        return $default;
    }

    // если есть — читаем
    $data = json_decode(file_get_contents($file), true);

    // если файл битый — пересоздаём
    if (!is_array($data)) {

        $default = [
            "stan" => [],
            "total" => [],
            "line" => [],
            "norma" => 0
        ];

        file_put_contents($file, json_encode($default, JSON_PRETTY_PRINT), LOCK_EX);

        return $default;
    }

    return $data;
}

function saveData($data) {
    file_put_contents("data.json", json_encode($data, JSON_PRETTY_PRINT), LOCK_EX);
}

// категории
$categories = [
    "DN LL", "DW LL", "DW RL", "GM RL", "GM LL",
    "GN RR", "GN LL", "GX LL", "GX RR",
    "TM LL", "TM RL", "NN RL",
];

// загрузка из JSON
$data = loadData();

if ($data) {
    $_SESSION['stan'] = $data['stan'];
    $_SESSION['total'] = $data['total'];
    $_SESSION['line'] = $data['line'];
    $_SESSION['norma'] = $data['norma'];
}

// инициализация
if (!isset($_SESSION['stan'])) {
    foreach ($categories as $cat) {
        $_SESSION['stan'][$cat] = 0;
        $_SESSION['total'][$cat] = 0;
    }
}

// линия
if (!isset($_SESSION['line'])) {
    $_SESSION['line'] = array_fill(0, 10, [
        'color' => 'gray',
        'type' => null,
        'text' => ''
    ]);
}

// ================= POST =================
if ($_SERVER['REQUEST_METHOD'] === 'POST') {

    // норма
    if (isset($_POST['norma'])) {
        $_SESSION['norma'] = (int)$_POST['norma'];
    }

    $input = isset($_POST['input']) ? trim($_POST['input']) : '';

    // обработка ввода
    if (
        $input !== '' &&
        !isset($_POST['clear_line']) &&
        !isset($_POST['reset'])
    ) {

        if (preg_match('/^(DN|DW|GM|GN|GX|TM|NN)\s+(LL|RL|RR)\s+\d{4}\s+(зел(ений|ёный)|жел(тий|тый))$/iu', $input)) {

            $display = preg_replace('/\s*(жел.*|зел.*)/iu', '', $input);

            $parts = explode(" ", $input);
            $key = null;

            if (count($parts) >= 2) {
                $key = $parts[0] . " " . $parts[1];

                if (isset($_SESSION['total'][$key])) {
                    $_SESSION['total'][$key]++;
                }
            }

            $color = "gray";
            if (stripos($input, "жел") !== false) $color = "yellow";
            if (stripos($input, "зел") !== false) $color = "green";

            array_shift($_SESSION['line']);
            $_SESSION['line'][] = [
                'color' => $color,
                'type' => $key,
                'text' => $display
            ];
        }
    }

    // reset
    if (isset($_POST['reset'])) {
        foreach ($categories as $cat) {
            $_SESSION['total'][$cat] = 0;
        }
    }

    // очистка схемы
    if (isset($_POST['clear_line'])) {
        $_SESSION['line'] = array_fill(0, 10, [
            'color' => 'gray',
            'type' => null,
            'text' => ''
        ]);
    }

    // ✅ ВАЖНО — СОХРАНЕНИЕ В КОНЦЕ
    saveData([
        'stan' => $_SESSION['stan'],
        'total' => $_SESSION['total'],
        'line' => $_SESSION['line'],
        'norma' => $_SESSION['norma'] ?? 0
    ]);


// ✅ редирект только после POST
    header("Location: " . $_SERVER['PHP_SELF'], true, 303);
    exit;
}
// ================= ЛОГИКА =================

// пересчёт уникальных
foreach ($categories as $cat) {
    $_SESSION['stan'][$cat] = 0;
}

$unique = [];

foreach ($_SESSION['line'] as $item) {
    if (!empty($item['type'])) {
        $unique[$item['type']] = true;
    }
}

foreach ($unique as $type => $_) {
    if (isset($_SESSION['stan'][$type])) {
        $_SESSION['stan'][$type] = 1;
    }
}

// итог
$total_all = array_sum($_SESSION['total']);
$norma = $_SESSION['norma'] ?? 0;
$left = max(0, $norma - $total_all);
?>

<?php
// ➤ ПЕРЕСЧЁТ Stan (уникальные)
foreach ($categories as $cat) {
    $_SESSION['stan'][$cat] = 0;
}

$unique = [];

foreach ($_SESSION['line'] as $item) {
    if (!empty($item['type'])) {
        $unique[$item['type']] = true;
    }
}

foreach ($unique as $type => $_) {
    if (isset($_SESSION['stan'][$type])) {
        $_SESSION['stan'][$type] = 1;
    }
}

// ➤ ОБЩЕЕ КОЛ-ВО
$total_all = array_sum($_SESSION['total']);

// ➤ НОРМА
$norma = $_SESSION['norma'] ?? 0;

// ➤ ОСТАЛОСЬ
$left = max(0, $norma - $total_all);
?>

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Мониторинг</title>

<style>
body {
    font-family: Arial;
    background: #1e1e1e;
    color: #fff;
    margin: 0;
}

.container {
    width: 95%;
    margin: 5px auto;
    text-align: center;
}

.input-box {
    display: flex;
    justify-content: center;
}

.controls input {
    width: 100px;
    padding: 6px;
    font-size: 12px;
}

.controls button {
    padding: 4px 8px;
    font-size: 12px;
}

.box {
    border: 3px solid #fff;
    padding: 20px;
    background: #2b2b2b;
    height: 60vh;
    overflow-y: auto;

    display: block; /* или вообще убрать display */
}

table {
    width: 100%;
    font-size: 20px;
}

td, th {
    text-align: left;
    padding: 10px;
}

td:nth-child(2) { color: #4caf50; }
td:nth-child(3) { color: #ffc107; }

/* линия */
.line {
    margin-top: 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
}

.row {
    display: flex;
    gap: 10px;
    width: 100%;
}

.block {
    flex: 1;
    height: 50px;      /* было 80 → меньше */
    border: 2px solid #fff;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 14px;   /* уменьшили текст */
    font-weight: bold;
    text-align: center;
    color: #000;
}

.yellow { background: yellow; }
.green { background: green; }
.gray { background: #444; }

#clock {
    font-size: 65px;
    font-weight: bold;
    text-align: center;
    margin: 10px 60px 0 90px; /* 👈 уменьшили сверху */
    letter-spacing: 3px;
}

#shift {
    position: absolute;
    top: 10px;
    left: 20px;
    font-size: 40px;
    font-weight: bold;
}


/* верхний правый блок */
.controls {
    position: fixed;
    top: 10px;
    right: 80px;
    display: flex;
    gap: 5px;
}

/* кнопка ⚙️ */
#togglePanel {
    position: fixed;
    top: 10px;
    right: 20px;
    z-index: 1000;
}

/* панель */
#sidePanel {
    position: fixed;
    top: 50px;
    right: -220px;
    width: 200px;
    background: #2b2b2b;
    border: 2px solid #fff;
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    transition: right 0.3s;
}

/* открыта */
#sidePanel.active {
    right: 20px;
}

.stats {
    margin: 15px 0;
    font-size: 32px;
    display: flex;
    justify-content: space-around;
    font-weight: bold;
}

#normaBlock {
    font-size: 35px;
    font-weight: bold;
    text-align: center;
    margin-top: -10px;
}
</style>

</head>
<body>
<div id="clock"></div>
<div id="normaBlock">
    Norma: <?php echo $norma; ?>
</div>
<div id="shift"></div>

<div class="container">

<form method="POST">

    <!-- верхний правый блок -->
    <div class="controls">
    <input type="text" name="input" placeholder="GN RR 8002 green" autofocus>
    <input type="number" name="norma" placeholder="Норма"
    value="<?php echo $_SESSION['norma'] ?? ''; ?>">
</div>

    <!-- кнопка ⚙️ -->
    <button type="button" id="togglePanel">⚙️</button>

    <!-- выезжающая панель -->
    <div id="sidePanel">
        <button type="submit" name="reset">Resetuj</button>
        <button type="submit" name="clear_line">Resetuj schemat</button>
		
    </div>

</form>

<div class="box">
    <table>
        <tr>
            <th>Deska</th>
            <th>Bieżące</th>
            <th>Łącznie</th>
        </tr>

        <?php foreach ($categories as $cat): ?>
        <tr>
            <td><?php echo $cat; ?></td>
            <td><?php echo $_SESSION['stan'][$cat]; ?> szt</td>
            <td><?php echo $_SESSION['total'][$cat]; ?> szt</td>
        </tr>
        <?php endforeach; ?>
    </table>
</div>
<div class="stats">
    <div>ZROBIONO W TEJ ZMIANIE: <?php echo $total_all; ?></div>
    <div>POZOSTAŁO: <?php echo $left; ?></div>
    
</div>
<!-- линия -->
<div class="line">

    <!-- верх -->
    <div class="row">
        <?php for ($i = 4; $i >= 0; $i--): ?>
            <div class="block <?php echo $_SESSION['line'][$i]['color']; ?>">
                <?php echo $_SESSION['line'][$i]['text']; ?>
            </div>
        <?php endfor; ?>
    </div>

    <!-- низ -->
    <div class="row">
        <?php for ($i = 5; $i < 10; $i++): ?>
            <div class="block <?php echo $_SESSION['line'][$i]['color']; ?>">
                <?php echo $_SESSION['line'][$i]['text']; ?>
            </div>
        <?php endfor; ?>
    </div>

</div>
<script>
function updateClock() {
    const now = new Date();

    const h = String(now.getHours()).padStart(2, '0');
    const m = String(now.getMinutes()).padStart(2, '0');
    const s = String(now.getSeconds()).padStart(2, '0');

    document.getElementById('clock').textContent = `${h}:${m}:${s}`;
}

setInterval(updateClock, 1000);
updateClock();
</script>
<script>
function updateShift() {
    const now = new Date();
    const h = now.getHours();
    const m = now.getMinutes();
    const time = h * 60 + m; // минуты от начала суток

    let shift = "";

    // 1 смена: 06:30 - 14:20
    if (time >= (6*60+30) && time <= (14*60+20)) {
        shift = "Zmiana 1🌅 ";
    }
    // 2 смена: 14:30 - 22:20
    else if (time >= (14*60+30) && time <= (22*60+20)) {
        shift = "Zmiana 2☀️ ";
    }
    // 3 смена: 22:30 - 06:20 (через ночь)
    else {
        shift = "Zmiana 3🌙 ";
    }

    document.getElementById("shift").textContent = shift;
}

// обновление каждую секунду
setInterval(updateShift, 1000);
updateShift();
</script>
<script>
let focusTimer;

function setAutoFocus() {
    clearTimeout(focusTimer);

    focusTimer = setTimeout(function () {
        const input = document.querySelector('input[name="input"]');
        if (input && document.activeElement !== input) {
            input.focus();
        }
    }, 2000); // задержка 2 секунды
}

// при загрузке
document.addEventListener("DOMContentLoaded", function () {
    setAutoFocus();
});

// при любом клике на странице
document.addEventListener("click", function () {
    setAutoFocus();
});

// при потере фокуса
document.addEventListener("focusout", function () {
    setAutoFocus();
});
</script>
<script>
const btn = document.getElementById("togglePanel");
const panel = document.getElementById("sidePanel");

btn.addEventListener("click", function(e) {
    panel.classList.toggle("active");
});
</script>
<script>
let lastDataHash = null;

async function checkUpdates() {
    try {
        const response = await fetch('data.json?' + Date.now());
        const text = await response.text();

        // делаем "отпечаток" данных
        const hash = btoa(text);

        if (lastDataHash && lastDataHash !== hash) {
            // данные изменились → перезагрузка
            location.reload();
        }

        lastDataHash = hash;

    } catch (e) {
        console.log("Ошибка проверки обновлений");
    }
}

// проверка каждые 2 секунды
setInterval(checkUpdates, 2000);

// первый запуск
checkUpdates();
</script>
</body>
<script>
let timer;
const input = document.querySelector('input[name="input"]');

// авто-submit
input.addEventListener("input", function () {
    clearTimeout(timer);

    timer = setTimeout(() => {
        if (input.value.trim() !== "") {
            input.form.submit();
        }
    }, 800);
});

// очистка кнопкой
function clearInput() {
    input.value = "";
    input.focus();
}

// 🔥 ОЧЕНЬ ВАЖНО — очистка после перезагрузки
window.addEventListener("pageshow", function () {
    input.value = "";
});
</script>
</html>
	
