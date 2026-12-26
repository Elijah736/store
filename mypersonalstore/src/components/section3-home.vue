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
                    <p>42</p>
                    <p>Small makers</p>
                </div>
                <div class="section3-sub-card">
                    <P>100%</P>
                    <p>Considered</p>
                </div>
                <div class="section3-sub-card">
                    <p>24h</p>
                    <p>Fast dispatch</p>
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
    padding: 100px;
}


.scetion3-right-side-contents{
    display: flex;
}

.section3-colored-text{
    color: #FF5A36;
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-weight: 400;
}

.section3-right-side h1{
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 70px;
    color: #162623;
    font-weight: 400;
}

.section3-right-side p{
    color: rgb(56, 55, 55);
    font-family: 'Plus Jakarta Sans', sans-serif;
    padding: 30px;
}

.section3-sub-cards-container{
    text-align: center;
    padding: 20px;
    justify-content: left;
    display: flex;
    gap: 50px;
    font-size: 18px;
    font-weight: 400;
}

</style>