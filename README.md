// Loading 3 detik
setTimeout(() => {
    document.getElementById("loading").classList.add("hidden");
    document.getElementById("giftPage").classList.remove("hidden");
}, 3000);

// Membuka hadiah
function openGift() {
    document.getElementById("giftPage").classList.add("hidden");
    document.getElementById("surprise").classList.remove("hidden");

    // Putar musik (setelah klik, browser mengizinkan)
    document.getElementById("music").play();

    // Mulai hujan hati
    setInterval(createHeart, 300);
}

// Halaman terakhir
function love() {
    document.getElementById("surprise").classList.add("hidden");
    document.getElementById("lovePage").classList.remove("hidden");
}

// Hujan hati
function createHeart() {
    const heart = document.createElement("div");

    heart.classList.add("heart");
    heart.innerHTML = "💙";

    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.fontSize = (20 + Math.random() * 30) + "px";
    heart.style.animationDuration = (4 + Math.random() * 3) + "s";

    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 7000);
}

// Slider foto
const photos = [
    "foto1.jpg",
    "foto2.jpg",
    "foto3.jpg",
    "foto4.jpg",
    "foto5.jpg"
];

let index = 0;

setInterval(() => {
    const slide = document.getElementById("slide");
    if (!slide) return;

    index++;
    if (index >= photos.length) index = 0;

    slide.src = photos[index];
}, 2500);
