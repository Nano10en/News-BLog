<template>
    <div class="info">
        <div class="main-text">
            <h1>3 основные сферы применения языка Python</h1>
            <p>До начала активного изучения любого языка <br>
                прграммирования правильно было бы задуматься о сферах <br>
                его применения. Мы расскажем про 3 самые популярные <br>
                сферы применения языка Python</p>
            <button>Читать далее</button>
        </div>
        <div class="right-image">
            <img src="img/mozila.png" alt="mozila">
        </div>
    </div>
</template>

<script>
    export default {

    }
</script>

<style lang="scss" scoped>

$mainColor: #932228;
$borderColor: #DBDBDB;

.info {
    display: flex;
    background: $mainColor;
    color: #fff;
    padding: 40px 2.5%;
    margin-bottom: 40px;

    @media (max-width: 1300px) {
        flex-direction: column;
    }

    @media (min-width: 769px) {
        width: 80%;
        margin: 20px auto;
    }

    @media (max-width: 768px) {
        width: 100%;
        margin-bottom: 20px;
    }

    .main-text {
        @media (max-width: 1300px) {
            margin-bottom: 20px;
        }

        h1 {
            font-weight: 300;
            font-size: 4em;
            margin-bottom: 30px;
            
            @media (max-width: 420px) {
                font-size: 2em;
            }
        }

        p {
            font-size: 1.5em;
            font-weight: 100;
            line-height: 30px;
            margin-bottom: 20px;

            @media (max-width: 420px) {
                font-size: 1em;
                line-height: 20px;
            }
        }

        button {
            padding: 10px 12px;
            font-size: 0.9em;
            border: 0;
            background: #DD163D;
            color: #fff;
            border-radius: 5px;
            cursor: pointer;
            transition: all 500ms ease;

            &:hover {
                transform: scale(1.1);
            }
        }
    }

    .right-image {
        img {
            border: 3px solid #fff;

            @media (max-width: 1300px) {
                width: 100%;
            }

            @media (min-width: 1300px) {
                width: 600px;
            }
        }
    }
}
</style>