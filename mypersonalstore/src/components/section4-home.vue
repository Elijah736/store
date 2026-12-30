<template>
    <div class="section4-container">
        <div class="section4-sub-container">
            <p class="section4-p-tag1">keep in touch</p>
            <h1>A little goodness,<br> delivered</h1>
            <p class="section4-p-tag2">New finds, maker stories, and 10% off your first order.</p>
            <div class="section4-input-class">
                <input class="section4-input" type="text" placeholder="Your email address"> <div class="section4-input-side-text">sign me up &rarr;</div>
            </div>
        </div>
    </div>
</template>

<style scoped>

.section4-container{
    background-color: #F9F6F0;
    display: flex;
    justify-content: center;
}

.section4-sub-container{
    gap: 20px;
    text-align: center;
    display: flex;
    justify-content: center;
    flex-direction: column;
    padding: 100px;
}

.section4-p-tag1{
    color: #FF5A36;
    text-transform: uppercase;
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-size: 0.6rem;
    font-weight: 600;
    letter-spacing: 0.1rem;
}

h1{
    font-weight: 400;
    line-height: 0.88; 
    letter-spacing: -0.03em; 
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 90px;
    color: #162623;
}

.section4-p-tag2{
    color: rgb(109, 107, 107);
    font-family: 'Plus Jakarta Sans', sans-serif;
    font-size: 0.8rem;
    font-weight: 600;
    /* letter-spacing: 0.1cap;
    word-spacing: 10%; */
    padding: 20px;
}

.section4-input-class{
    display: flex;
    flex-direction: row;
    justify-content: center;
    font-family: 'Plus Jakarta Sans', sans-serif;
}

.section4-input-side-text{
    
}

.section4-input{
    font-family: 'Plus Jakarta Sans', sans-serif;
    background: #F9F6F0;
    border: none;
    border-bottom: 1px solid #162623;
    width: 100%;
    padding: 15px;
}

</style>