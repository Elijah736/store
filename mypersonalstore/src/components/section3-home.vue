<script>
import picture from '../assets/section3-picture.avif';
</script>

<template>
<div class="section3-container">
    <div class="section3-left-side">
        <img src="../assets/section3-picture.avif" alt="">
    </div>
    <div class="section3-right-side">
        <div class="section3-right-side-contents">
            <p><span class="section3-colored-text">Our point of view</span></p>
            <h1>Less noise. More <br>things you'll love</h1>
            <p>We partner with independent makers and thooughtful brands to bring together useful, beautiful objects. Every piece earns its place through quality, character, and lasting appeal</p>
            <hr>
            <div class="section3-sub-cards-container">
                <div class="section3-sub-card">
                    <p class="section3-stats-heading">42</p>
                    <p class="section3-stats-text">Small makers</p>
                </div>
                <div class="section3-sub-card">
                    <P class="section3-stats-heading">100%</P>
                    <p class="section3-stats-text">Considered</p>
                </div>
                <div class="section3-sub-card">
                    <p class="section3-stats-heading">24h</p>
                    <p class="section3-stats-text">Fast dispatch</p>
                </div>
            </div>
        </div>
    </div>
</div>
</template>

<style scoped>

.section3-container{
    background: #9ec9b7;
    padding-top: 50px;
    /* margin-bottom: 50px; */
    display: flex;
    justify-content: center;
    gap: 20px;
}

.section3-right-side-contents hr {
    width: 100%;
    border: none;
    border-top: 1px solid rgba(22, 38, 35, 0.3);
    margin: 20px 0;
}

.section3-left-side{
    width: 50%;
    height: 100vh;
    width: 1000px;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
}

.section3-left-side img{
    border-radius: 300px 300px 20px 20px;
    width: 500px;
    height: 700px;
    object-fit: cover;
}

.section3-right-side{
    display: flex;
    width: 50%;
    justify-content: center;
    align-items: center;
    padding: 80px;
}


.section3-right-side-contents {
    display: flex;
    justify-content: center;
    text-align: left;
    flex-direction: column;
    padding: 0;
    margin: 0;
    width: 100%;
}

.section3-colored-text{
    color: #FF5A36;
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-weight: 400;
}

.section3-right-side h1 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 70px;
    color: #162623;
    font-weight: 400;
    line-height: 1.2;
    margin: 10px 0;
}

.section3-right-side-contents > p {
    color: rgb(56, 55, 55);
    font-family: 'Plus Jakarta Sans', sans-serif;
    padding: 0;
    line-height: 1.8;
    margin: 0 0 20px;
}

.section3-sub-cards-container {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    width: 100%;
    gap: 60px;
    padding: 25px 0;
}

.section3-sub-card {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    flex: 1;
    min-width: 0;
    gap: 12px;
}

.section3-stats-heading{
    font-family: 'Playfair Display', Georgia, serif;
    font-weight: 800;
    font-size: 25px;
}

.section3-stats-text{
    color: rgb(56, 55, 55);
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-size: 13px;
    font-weight: 400;
}


/* Responsiveness */

@media (max-width: 990px) {
    .section3-container {
        flex-direction: column;
        align-items: center;
        padding-top: 48px;
        gap: 0;
    }

    .section3-left-side,
    .section3-right-side {
        width: 100%;
        height: auto;
    }

    .section3-left-side {
        padding: 0 24px;
    }

    .section3-left-side img {
        width: 100%;
        max-width: 420px;
        height: 520px;
        border-radius: 220px 220px 20px 20px;
    }

    .section3-right-side {
        padding: 40px 24px 56px;
    }

    .section3-right-side h1 {
        font-size: 48px;
        line-height: 1.1;
    }

    .section3-sub-cards-container {
        gap: 24px;
    }
}

@media (max-width: 600px) {
    .section3-container {
        padding-top: 36px;
    }

    .section3-left-side {
        padding: 0 16px;
    }

    .section3-left-side img {
        max-width: 100%;
        height: 380px;
        border-radius: 180px 180px 16px 16px;
    }

    .section3-right-side {
        padding: 32px 16px 44px;
    }

    .section3-right-side h1 {
        font-size: 36px;
        line-height: 1.12;
    }

    .section3-right-side h1 br {
        display: none;
    }

    .section3-right-side-contents > p {
        font-size: 14px;
        line-height: 1.65;
    }

    .section3-sub-cards-container {
        gap: 16px;
        padding: 16px 0 0;
    }

    .section3-stats-heading {
        font-size: 22px;
    }

    .section3-stats-text {
        font-size: 12px;
    }
}

@media (max-width: 480px) {
    .section3-left-side img {
        height: 320px;
        border-radius: 150px 150px 16px 16px;
    }

    .section3-right-side h1 {
        font-size: 32px;
    }

    .section3-sub-cards-container {
        flex-wrap: wrap;
        gap: 20px;
    }

    .section3-sub-card {
        flex: 1 1 40%;
    }
}

</style>