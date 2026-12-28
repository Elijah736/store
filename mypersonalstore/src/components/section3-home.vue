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
    margin-top: 50px;
    margin-bottom: 50px;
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

</style>