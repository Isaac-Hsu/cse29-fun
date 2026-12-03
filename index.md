## very original text


> go to [page2](https://isaac-hsu.github.io/cse29-fun/page2)




<style>
body {
    background: #10101c;
}

.cursor-glow {
    position: fixed;
    width: 350px;
    height: 350px;
    border-radius: 50%;
    background: radial-gradient(
        circle,
        rgba(120, 80, 255, 0.25),
        transparent 70%
    );
    pointer-events: none;
    transform: translate(-50%, -50%);
    z-index: -1;
}
</style>

<div class="cursor-glow" id="glow"></div>

<script>
document.addEventListener("mousemove", (e) => {
    const glow = document.getElementById("glow");
    glow.style.left = e.clientX + "px";
    glow.style.top = e.clientY + "px";
});
</script>
