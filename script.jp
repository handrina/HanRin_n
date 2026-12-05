
// ===============================
// HANDRINA SULISTIA
// PERSONAL BRANDING WEBSITE
// ===============================

// Mengambil tombol menu dan daftar navigasi
const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");

// Membuka dan menutup menu navigasi
if (menuToggle && navLinks) {
    menuToggle.addEventListener("click", function () {
        navLinks.classList.toggle("active");

        const isOpen = navLinks.classList.contains("active");

        menuToggle.setAttribute("aria-expanded", isOpen);
        menuToggle.setAttribute(
            "aria-label",
            isOpen ? "Tutup menu" : "Buka menu"
        );

        menuToggle.textContent = isOpen ? "✕" : "☰";
    });

    // Menutup menu setelah salah satu tautan diklik
    document.querySelectorAll(".nav-links a").forEach(function (link) {
        link.addEventListener("click", function () {
            navLinks.classList.remove("active");
            menuToggle.textContent = "☰";
            menuToggle.setAttribute("aria-expanded", "false");
            menuToggle.setAttribute("aria-label", "Buka menu");
        });
    });
}

// Menutup menu ketika pengguna menekan tombol Escape
document.addEventListener("keydown", function (event) {
    if (event.key === "Escape" && navLinks && menuToggle) {
        navLinks.classList.remove("active");
        menuToggle.textContent = "☰";
        menuToggle.setAttribute("aria-expanded", "false");
        menuToggle.setAttribute("aria-label", "Buka menu");
    }
});
