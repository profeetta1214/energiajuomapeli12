
<!DOCTYPE html>
<html lang="fi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Energy Clicker</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #101b17;
    color: white;
    text-align: center;
}

header {
    padding: 25px;
    background: linear-gradient(135deg, #193c29, #397b36);
}

header h1 {
    margin: 0;
    font-size: 35px;
    color: #b7ff52;
}

.stats {
    display: flex;
    justify-content: center;
    gap: 12px;
    flex-wrap: wrap;
    margin: 20px;
}

.stat {
    background: #1c3027;
    border: 1px solid #47764b;
    padding: 15px;
    border-radius: 12px;
    min-width: 120px;
}

.stat h2 {
    margin: 5px;
    color: #b7ff52;
}

.game {
    padding: 20px;
}

#can {
    font-size: 100px;
    background: none;
    border: none;
    cursor: pointer;
    transition: transform 0.1s;
}

#can:hover {
    transform: scale(1.1);
}

#can:active {
    transform: scale(0.9);
}

.shop {
    max-width: 520px;
    margin: 25px auto;
    padding: 20px;
    background: #1c3027;
    border-radius: 15px;
}

.upgrade {
    width: 100%;
    margin: 7px 0;
    padding: 14px;
    border: 1px solid #47764b;
    border-radius: 9px;
    background: #315a3c;
    color: white;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
    align-items: center;
    text-align: left;
    gap: 10px;
}

.upgrade:hover:not(:disabled) {
    background: #477d4c;
}

.upgrade:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

.price {
    color: #b7ff52;
    font-weight: bold;
    white-space: nowrap;
}

#boost {
    background: #b7ff52;
    color: #142414;
    padding: 14px 25px;
    border: none;
    border-radius: 10px;
    font-weight: bold;
    cursor: pointer;
}

#boost:disabled {
    opacity: .4;
    cursor: not-allowed;
}

#message {
    color: #b7ff52;
    min-height: 24px;
}

footer {
    padding: 20px;
    color: #8da597;
}

hr {
    border-color: #47764b;
    margin: 20px 0;
}

#reset {
    padding: 10px 20px;
    border-radius: 8px;
    background: #9c3939;
    color: white;
    border: none;
    cursor: pointer;
    margin: 15px;
}

</style>
</head>

<body>

<header>
    <h1>⚡ ENERGY CLICKER ⚡</h1>
    <p>Rakenna oma energiajuomaimperiumisi!</p>
</header>

<div class="stats">

    <div class="stat">
        <h2 id="energy">0</h2>
        Energiaa ⚡
    </div>

    <div class="stat">
        <h2 id="perSecond">0</h2>
        Energiaa / sekunti
    </div>

    <div class="stat">
        <h2 id="clickPower">1</h2>
        Energiaa / klikkaus
    </div>

</div>

<div class="game">

    <h2>Klikkaa energiajuomaa!</h2>

    <button id="can" onclick="clickCan()">
        🥤
    </button>

    <p id="message">Klikkaa tölkkiä kerätäksesi energiaa!</p>

    <p>
        Yhteensä kerätty:
        <span id="total">0</span> ⚡
    </p>

</div>

<div class="shop">

    <h2>🛒 KAUPPA</h2>

    <button class="upgrade" onclick="buy(0)">
        <span>🥤 Pieni tölkki<br>+1 energiaa/s</span>
        <span class="price" id="price0">15 ⚡</span>
    </button>

    <button class="upgrade" onclick="buy(1)">
        <span>🏪 Kioski<br>+5 energiaa/s</span>
        <span class="price" id="price1">100 ⚡</span>
    </button>

    <button class="upgrade" onclick="buy(2)">
        <span>🏭 Juomatehdas<br>+25 energiaa/s</span>
        <span class="price" id="price2">200 ⚡</span>
    </button>

    <button class="upgrade" onclick="buy(3)">
        <span>🚚 Energiajuomarekka<br>+120 energiaa/s</span>
        <span class="price" id="price3">2500 ⚡</span>
    </button>

    <button class="upgrade" onclick="buy(4)">
        <span>🌎 Maailmanimperiumi<br>+600 energiaa/s</span>
        <span class="price" id="price4">12000 ⚡</span>
    </button>

    <button class="upgrade" onclick="buy(5)">
        <span>🧪 Salainen resepti<br>+3000 energiaa/s</span>
        <span class="price" id="price5">60000 ⚡</span>
    </button>

    <hr>

    <h2>🤖 AUTOMAATTINEN CLICKERI</h2>

    <button class="upgrade" onclick="buyAutoClicker()">
        <span>
            🤖 Automaattinen clickeri
            <br>
            <small>
                Taso: <span id="autoLevel">0</span>
                <br>
                <span id="autoPower">Ei ostettu</span>
            </small>
        </span>

        <span class="price" id="autoPrice">5 ⚡</span>
    </button>

    <p style="color:#b7ff52;font-size:13px">
        Jokainen taso lisää yhden automaattisen klikkauksen sekunnissa!
    </p>

    <hr>

    <h2>🚀 TEHOSTEET</h2>

    <button id="boost" onclick="buyBoost()">
        Tuplaklikkaus – 5 ⚡
    </button>

</div>

<button id="reset" onclick="resetGame()">
    🔄 Nollaa peli
</button>

<footer>
    <p>⚡ ENERGY CLICKER © 2026</p>
    <p>Kerää miljoona energiaa ja tule legendaksi! tekiat leo,verner</p>
</footer>

<script>

// PELIN MUUTTUJAT

let energy = 0;
let total = 0;

let clickPower = 1;
let multiplier = 1;
let boostBought = false;

// AUTOMAATTINEN CLICKERI

let autoLevel = 0;
let autoPrice = 500;

// TUOTANTOPÄIVITYKSET

const upgrades = [
    { name: "Pieni tölkki", power: 1, cost: 15, owned: 0 },
    { name: "Kioski", power: 5, cost: 100, owned: 0 },
    { name: "Tehdas", power: 25, cost: 500, owned: 0 },
    { name: "Rekka", power: 120, cost: 2500, owned: 0 },
    { name: "Imperiumi", power: 600, cost: 12000, owned: 0 },
    { name: "Superresepti", power: 3000, cost: 60000, owned: 0 }
];

// NUMEROIDEN MUOTOILU

function format(number) {
    return Math.floor(number).toLocaleString("fi-FI");
}

// MANUAALINEN KLIKKAUS

function clickCan() {

    let earned = clickPower * multiplier;

    energy += earned;
    total += earned;

    document.getElementById("message").textContent =
        "+" + format(earned) + " energiaa! ⚡";

    update();
}

// TUOTANNON LASKEMINEN

function getProduction() {

    let production = 0;

    upgrades.forEach(upgrade => {
        production += upgrade.power * upgrade.owned;
    });

    return production;
}

// KOKONAISTUOTANTO

function getTotalProduction() {

    return getProduction() +
        autoLevel * clickPower * multiplier;
}

// TAVALLISET PÄIVITYKSET

function buy(index) {

    let upgrade = upgrades[index];

    if (energy >= upgrade.cost) {

        energy -= upgrade.cost;

        upgrade.owned++;

        upgrade.cost = Math.floor(
            upgrade.cost * 1.16
        );

        document.getElementById("message").textContent =
            "Ostit: " + upgrade.name + "! 🎉";

        update();
    }
}

// AUTOMAATTISEN CLICKERIN OSTAMINEN JA PÄIVITTÄMINEN

function buyAutoClicker() {

    if (energy >= autoPrice) {

        energy -= autoPrice;

        autoLevel++;

        autoPrice = Math.floor(autoPrice * 1.8);

        document.getElementById("message").textContent =
            "Automaattinen clickeri päivitetty tasolle " +
            autoLevel + "! 🤖";

        update();
    }
}

// AUTOMAATTINEN KLIKKAAMINEN

function autoClick() {

    if (autoLevel > 0) {

        let earned =
            autoLevel * clickPower * multiplier;

        energy += earned;
        total += earned;

        update();
    }
}

// TUPLAKLIKKAUS

function buyBoost() {

    if (energy >= 250 && !boostBought) {

        energy -= 250;

        multiplier = 2;

        boostBought = true;

        document.getElementById("message").textContent =
            "Tuplaklikkaus ostettu! 🚀";

        document.getElementById("boost").textContent =
            "✓ Tuplaklikkaus ostettu";

        update();
    }
}

// KAIKKIEN TIETOJEN PÄIVITYS

function update() {

    document.getElementById("energy").textContent =
        format(energy);

    document.getElementById("total").textContent =
        format(total);

    document.getElementById("perSecond").textContent =
        format(getTotalProduction());

    document.getElementById("clickPower").textContent =
        format(clickPower * multiplier);

    // TAVALLISET PÄIVITYKSET

    upgrades.forEach((upgrade, index) => {

        let button =
            document.querySelectorAll(".upgrade")[index];

        document.getElementById("price" + index).textContent =
            format(upgrade.cost) + " ⚡";

        button.disabled = energy < upgrade.cost;

    });

    // AUTOMAATTINEN CLICKERI

    document.getElementById("autoLevel").textContent =
        autoLevel;

    document.getElementById("autoPrice").textContent =
        format(autoPrice) + " ⚡";

    document.getElementById("autoPower").textContent =
        autoLevel > 0
        ? autoLevel + " klikkausta sekunnissa"
        : "Ei vielä ostettu";

    // AUTOMAATTISEN CLICKERIN OSTONAPPI

    let autoButton =
        document.getElementById("autoLevel").closest("button");

    autoButton.disabled = energy < autoPrice;

    // TEHOSTE

    document.getElementById("boost").disabled =
        energy < 250 || boostBought;

}

// AUTOMAATTINEN TUOTANTO

setInterval(() => {

    let production = getTotalProduction();

    energy += production;
    total += production;

    update();

}, 1000);

// TALLENNUS

function saveGame() {

    const save = {
        energy,
        total,
        clickPower,
        multiplier,
        boostBought,
        autoLevel,
        autoPrice,
        upgrades
    };

    localStorage.setItem(
        "energyClickerSave",
        JSON.stringify(save)
    );
}

// PELIN LATAAMINEN

function loadGame() {

    let saved = localStorage.getItem("energyClickerSave");

    if (!saved) return;

    try {

        let data = JSON.parse(saved);

        energy = data.energy ?? 0;
        total = data.total ?? 0;
        clickPower = data.clickPower ?? 1;
        multiplier = data.multiplier ?? 1;
        boostBought = data.boostBought ?? false;
        autoLevel = data.autoLevel ?? 0;
        autoPrice = data.autoPrice ?? 500;

        if (Array.isArray(data.upgrades) &&
            data.upgrades.length === upgrades.length) {

            data.upgrades.forEach((savedUpgrade, index) => {
                upgrades[index].owned = savedUpgrade.owned ?? 0;
                upgrades[index].cost = savedUpgrade.cost ??
                    upgrades[index].cost;
            });

        }

        if (boostBought) {
            document.getElementById("boost").textContent =
                "✓ Tuplaklikkaus ostettu";
        }

    } catch (error) {
        console.warn("Tallennuksen lataaminen epäonnistui.");
    }
}

// PELIN NOLLAAMINEN

function resetGame() {

    if (!confirm("Haluatko varmasti nollata koko pelin?")) {
        return;
    }

    energy = 0;
    total = 0;
    clickPower = 1;
    multiplier = 1;
    boostBought = false;

    autoLevel = 0;
    autoPrice = 200;

    upgrades.forEach(upgrade => {
        upgrade.owned = 0;
    });

    upgrades[0].cost = 15;
    upgrades[1].cost = 100;
    upgrades[2].cost = 200;
    upgrades[3].cost = 2500;
    upgrades[4].cost = 12000;
    upgrades[5].cost = 60000;

    localStorage.removeItem("energyClickerSave");

    document.getElementById("boost").textContent =
        "Tuplaklikkaus – 5 ⚡";

    document.getElementById("message").textContent =
        "Uusi peli aloitettu! ⚡";

    update();
}

// KÄYNNISTYS

loadGame();
update();

// AUTOMAATTINEN TALLENNUS 5 SEKUNNIN VÄLEIN

setInterval(saveGame, 5000);

// TALLENNA MYÖS SIVULTA POISTUESSA

window.addEventListener("beforeunload", saveGame);

</script>

</body>
</html>
