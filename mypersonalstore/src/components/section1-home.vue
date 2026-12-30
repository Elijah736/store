<script setup>
import HomePicture from '../assets/homepicture.avif';
</script>

<template>
    <section class="section1-container">
        <div class="section1-left-side">
            <p class="section1-eyebrow">THE NEW EVERYDAY</p>
            <h1>
                Good<br> things,<br> <span>Beautifully</span><br> chosen.
            </h1>
            <p class="section1-subtext">
                Thoughtful pieces for home, wardrobe, and everywhere in between. Selected for the way you really live
            </p>
            <div class="section1-button-container">
                <button class="section1-shop-btn">Shop the collection &rarr;</button>
                <button class="section1-why-btn">Why Mero</button>
            </div>
        </div>
        <div class="section2-right-side">
            <div class="section2-image">
                <img :src="HomePicture" alt="Mero lifestyle collection">
            </div>
        </div>
    </section>
</template>

<style scoped>
.section1-container {
    background-color: #F9F6F0;
    display: flex;
    align-items: stretch;
    min-height: 100svh;
    width: 100%;
    overflow-x: clip;
}

.section1-left-side {
    width: 50%;
    padding: clamp(2rem, 5vw, 5rem) clamp(1.5rem, 4vw, 4rem) clamp(2rem, 5vw, 5rem) clamp(1.5rem, 6vw, 6.25rem);
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 1.25rem;
}

.section1-left-side span {
    color: #FF5A36;
    font-style: italic;
}

.section1-eyebrow,
.section1-subtext {
    color: rgb(173, 171, 171);
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-size: clamp(0.875rem, 1.1vw, 1rem);
    line-height: 1.5;
    max-width: 46ch;
}

.section1-eyebrow {
    letter-spacing: 0.12em;
}

.section1-left-side h1 {
    font-weight: 400;
    line-height: 0.9;
    letter-spacing: -0.03em;
    font-family: 'Playfair Display', Georgia, serif;
    font-size: clamp(3.25rem, 8.2vw, 9.375rem);
    color: #162623;
}

.section1-button-container {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    padding-top: 0.5rem;
}

.section1-shop-btn,
.section1-why-btn {
    font-family: 'Plus Jakarta Sans', sans-serif;
    letter-spacing: -0.01em;
    font-size: 13px;
    font-weight: 600;
    padding: 14px 24px;
    border-radius: 30px;
    white-space: nowrap;
    cursor: pointer;
    transition: transform 0.25s ease, background-color 0.25s ease, color 0.25s ease, border-color 0.25s ease;
}

.section1-shop-btn {
    color: white;
    border: 1px solid #162623;
    background-color: #162623;
}

.section1-shop-btn:hover {
    transform: translateY(-4px);
    background-color: #FF5A36;
    border-color: #FF5A36;
    color: white;
}

.section1-why-btn {
    color: #162623;
    border: 1px solid #162623;
    background-color: #F9F6F0;
}

.section1-why-btn:hover {
    background-color: #162623;
    color: white;
}

.section2-right-side {
    width: 50%;
    display: flex;
    overflow: hidden;
}

.section2-image {
    width: 100%;
    height: 100%;
}

.section2-right-side img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Responsiveness */

/* Responsiveness */

@media (max-width: 990px) {
    .section1-container {
        flex-direction: column;
        width: 100%;
    }

    .section1-left-side,
    .section2-right-side {
        width: 100%;
        height: auto;
        margin-left: 0;
    }

    .section1-left-side {
        padding: 48px 24px 32px;
    }

    .section1-left-side h1 {
        font-size: 72px;
        line-height: 0.92;
    }

    .section1-left-side p {
        padding: 12px 0;
    }

    .section1-button-container {
        padding: 12px 0 0;
        flex-wrap: wrap;
    }

    .section2-right-side {
        height: 420px;
    }

    .section2-image {
        width: 100%;
        height: 100%;
    }

    .section2-right-side img {
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
    }
}

@media (max-width: 600px) {
    .section1-left-side {
        padding: 36px 16px 24px;
    }

    .section1-left-side h1 {
        font-size: 50px;
        line-height: 0.94;
    }

    .section1-left-side p {
        font-size: 14px;
        line-height: 1.5;
        word-spacing: normal;
    }

    .section1-left-side p br {
        display: none;
    }

    .section2-right-side {
        height: 320px;
    }
}

@media (max-width: 480px) {
    .section1-button-container {
        flex-direction: column;
        width: 100%;
    }

    .section1-shop-btn,
    .section1-why-btn {
        width: 100%;
        padding: 14px 16px;
        font-size: 13px;
    }
}

</style>
