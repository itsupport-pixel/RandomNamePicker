let entries = [];
const myName = "IKAW"; // replace with your name for fun

function addName() {
    const input = document.getElementById("nameInput");
    const name = input.value.trim();
    if (!name) return;

    const luckyMode = document.getElementById("luckyMode").checked;

    // normal entry
    entries.push(name);

    // if lucky mode ON and name matches, extra entries
    if (luckyMode && name === myName) {
        entries.push(name, name); // +2 entries
    }

    input.value = "";
    updateList();
}

function updateList() {
    const list = document.getElementById("nameList");
    const count = document.getElementById("count");

    list.innerHTML = "";
    entries.forEach((n, i) => {
        list.innerHTML += `<li>${i + 1}. ${n}</li>`;
    });

    count.innerText = `Total Entries: ${entries.length}`;
}

function pickWinner() {
    if (entries.length === 0) return;

    // small suspense
    const winnerText = document.getElementById("winner");
    winnerText.innerText = "🎉 Picking...";
    setTimeout(() => {
        const randomIndex = Math.floor(Math.random() * entries.length);
        winnerText.innerText = `🎁 Winner: ${entries[randomIndex]}`;
    }, 1500);
}
	