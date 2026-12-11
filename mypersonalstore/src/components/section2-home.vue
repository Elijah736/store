<script setup>
import picture1 from '../assets/picture1.avif';
import picture2 from '../assets/picture2.avif';
import picture3 from '../assets/picture3.avif';
import picture4 from '../assets/picture4.avif';
</script>

<template>
    <div class="section2-container">
        <div class="section2-header">
            <p>picked for you</p>
            <h1>Worth Keeping Close.</h1>
            <!-- <button>Shop All &rarr;</button> -->
        </div>
        <div class="section2-items">
            <div class="section2-cards-container">
                <div class="section2-card">
                    <img src="../assets/picture1.avif" alt="">
                    <p>Accessories</p>
                    <p>Solstice Sunglasses</p>
                    <p>78$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture2.avif" alt="">
                    <p>Jewelry</p>
                    <p>Luna Pearl Drops</p>
                    <p>56$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture3.avif" alt="">
                    <p>Home</p>
                    <p>Sunday Table Set</p>
                    <p>94$</p>
                </div>
                <div class="section2-card">
                    <img src="../assets/picture4.avif" alt="">
                    <p>Accessories</p>
                    <p>Studio Timepiece</p>
                    <p>128$</p>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.section2-container{
    display: flex;
    justify-content: center;
    flex-direction: column;
}

.section2-header{
    padding: 10px;
    text-align: left;
    margin-left: 170px;
}

.section2-header h1{
    font-size: 70px;
    font-family: 'Playfair Display', Georgia, serif;
    color: #162623;
    font-weight: 500;
}

.section2-header p{
    font-family: 'Plus Jakarta Sans', sans-serif;
    color: #FF5A36;
    text-transform: uppercase;
    font-weight: 600;
    font-size: 12px;
    letter-spacing: 0.5cap;
}

.section2-items {
    justify-content: center;
    display: flex;
    flex-direction: row;
}

.section2-cards-container{
    padding: 50px;
    display: flex;
    justify-content: center;
    gap: 50px;
    flex-wrap: wrap;
}

.section2-card{
    display: flex;
    justify-content: center;
    flex-direction: column;
    overflow: hidden;
    width: 350px;
    height: auto;
    object-fit: cover;
    /* padding: 10px; */
}

.section2-card p{
    padding: 5px;
    
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-weight: 500;

}

.section2-card img{
    display: flex;
    flex-direction: column;
    justify-content: center;
    border-radius: 20px;
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}
</style>