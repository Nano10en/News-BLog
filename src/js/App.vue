<template>
    <Header v-model="search"></Header>
    <Info></Info>
    <Main></Main>

    <div class="search" v-if="search">
        <div>
            <h2>Формат поиска</h2>
            <input type="text" placeholder="Поиск чего-либо">
            <button @click="search = !search">Закрыть</button>
        </div>
    </div>

    <footer>
        <p>Все права защищены &copy;</p>
    </footer>
</template>

<script>
    import Header from '../components/Header.vue';
    import Info from '../components/Info.vue';
    import Main from '../components/Main.vue';
    export default {
        components: {
            Header, Info, Main
        },
        data() {
            return {
                search: false
            }
        }
    }
</script>

<style lang="scss">
@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap');

$mainColor: #932228;
$borderColor: #DBDBDB;


* {
    padding: 0;
    margin: 0;
    outline: none;
    box-sizing: border-box;

}

body {
    background: #EFEFEF;
    font-size: 18px;
    font-family: "Inter", sans-serif;
    width: 100%;
}

.search {
    width: 100%;
    height: 100vh;
    background: silver;
    position: fixed;
    z-index: 100;
    left: 0;
    top: 0;
    background: rgb(194, 214, 214, 0.8);
    display: flex;
    align-items: center;
    flex-direction: column;

    >div {
        @media (max-width: 660px) {
            width: 90%;
            margin: 0 auto;
        }
    }
    
    h2 {
        color: $mainColor;
        font-weight: 600;
        margin-top: 200px;
        margin-bottom: 20px;
    }

    input {
        width: 600px;
        display: block;
        padding: 8px 10px;
        border-radius: 5px;
        border: 0;
        margin-bottom: 10px;

        @media (min-width: 660px) {
            width: 600px;
        }

        @media (max-width: 660px) {
            width: 100%;
            margin-bottom: 10px;
        }

            &:focus {
                border: 1px solid blue;
            }
    }

    button {
        padding: 8px 10px;
        font-size: 0.7em;
        border: 0;
        background: $mainColor;
        color: #fff;
        border-radius: 5px;
        cursor: pointer;
        transition: all 500ms ease;

            &:hover {
                transform: scale(1.1);
            }
    }
}

footer {
    height: 100px;
    border-radius: 10px;
    border: 2px solid $borderColor;
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: 600;

    @media (min-width: 769px) {
        width: 85%;
        margin: 0 auto;
    }

    @media (max-width: 768px) {
        width: 100%;
    }
}
</style>