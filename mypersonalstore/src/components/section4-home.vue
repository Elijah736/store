<template>
    <div class="section4-container">
        <div class="section4-sub-container">
            <p class="section4-p-tag1">keep in touch</p>
            <h1>A little goodness,<br> delivered</h1>
            <p class="section4-p-tag2">New finds, maker stories, and 10% off your first order.</p>
            <form class="underline-form">
                <input
                    type="email"
                    class="underline-input"
                    placeholder="Your email address"
                    required
                />
                <button type="submit" class="underline-submit">
                    SIGN ME UP <span aria-hidden="true">&rarr;</span>
                </button>
            </form>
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

.underline-form {
    margin-left: 65px;
    font-family: 'Plus Jakarta Sans', sans-serif;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    max-width: 520px;
    padding-bottom: 10px;
    border-bottom: 1.5px solid #1c1b19;
    background-color: #F9F6F0;
}

.underline-input {
    font-family: 'Plus Jakarta Sans', sans-serif;
    flex: 1;
    min-width: 0;
    border: none;
    outline: none;
    background: transparent;
    padding: 0;
    font-size: 15px;
    color: #1c1b19;
}

.underline-input::placeholder {
    font-family: 'Plus Jakarta Sans', sans-serif;
    color: #7c766f;
}

.underline-submit {
    font-family: 'Plus Jakarta Sans', sans-serif;
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    border: none;
    background: transparent;
    padding: 0;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.06em;
    color: #1c1b19;
    cursor: pointer;
    white-space: nowrap;
}



/* Responsiveness */

@media (max-width: 990px) {
    .section4-sub-container {
        width: 100%;
        padding: 72px 24px;
        align-items: center;
    }

    h1 {
        font-size: 60px;
        line-height: 0.96;
    }

    .section4-p-tag2 {
        padding: 8px 0;
        font-size: 0.9rem;
    }

    .underline-form {
        margin-left: 0;
        width: 100%;
        max-width: 480px;
    }
}

@media (max-width: 600px) {
    .section4-sub-container {
        padding: 56px 16px;
        gap: 16px;
    }

    h1 {
        font-size: 40px;
        line-height: 1.02;
    }

    .section4-p-tag2 {
        font-size: 0.85rem;
        line-height: 1.5;
    }

    .underline-form {
        max-width: 100%;
        gap: 12px;
    }

    .underline-input {
        font-size: 16px; /* prevents iOS auto-zoom when tapping the input */
    }
}

@media (max-width: 480px) {
    h1 {
        font-size: 34px;
    }

    .underline-form {
        flex-direction: column;
        align-items: stretch;
        border-bottom: none;
        padding-bottom: 0;
        gap: 14px;
    }

    .underline-input {
        border-bottom: 1.5px solid #1c1b19;
        padding-bottom: 10px;
        text-align: center;
    }

    .underline-submit {
        justify-content: center;
        padding: 12px 16px;
        border: 1px solid #162623;
        border-radius: 30px;
    }
}

</style>