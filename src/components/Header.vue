<template>
    <header>
        <div class="left-info">
            <img src="img/news.jpg" alt="logo">
            <div>
                <span>Nikita Velicko</span>
                <span>Blog</span>
            </div>
        </div>
        <div class="center-info">
            <input type="text" placeholder="Поиск" @click="changeValue">
        </div>
        <div class="rigth-info">
            <ul>
                <li><button>Главная</button></li>
                <li><button>Статьи</button></li>
                <li><button>Контакты</button></li>
            </ul>
        </div>
    </header>
</template>

<script>
    export default {
        name: 'Header',
        props: {
            modelValue: {
                type: Boolean,
                required: true
            }
        },
        methods: {
            changeValue() {
                this.$emit('update:modelValue', !this.modelValue)
            }
        }
    }
</script>

<style lang="scss" scoped>
$mainColor: #932228;
$borderColor: #DBDBDB;

header {
    background: #fff;
    display: flex;
    border-radius: 10px;
    border-bottom: 1px solid $borderColor;
    border-left: 2px solid $borderColor;
    
    @media (min-width: 1230px) {
        justify-content: space-between;
        align-items: center;
    }

    @media (max-width: 1230px) {
        flex-direction: column;
    }

    @media (min-width: 769px) {
        width: 80%;
        margin: 40px auto;
    }

    @media (max-width: 768px) {
        width: 100%;
        margin-bottom: 40px;
    }


    .left-info {
        display: flex;
        align-items: center;

        @media (max-width: 1230px) {
            margin: 5px auto;
            width: 90%;
        }

        img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            margin: 15px;
            border: 2px solid $mainColor;
        }

        div {
            span:first-of-type {
                font-weight: 800;
                font-size: 1.5em;
                display: block;
            }

            span:last-of-type {
                color: $mainColor;
                font-weight: 800;
                font-size: 1.2em;
            }
        }

    }

    .center-info {
        @media (max-width: 1230px) {
            margin: 20px 5%;
            width: 90%;
        }

        input {
            border: 1px solid $borderColor;
            height: 15px;
            border-radius: 5px;
            padding: 15px;

            @media (min-width: 1230px) {
                width: 280px;
            }

            @media (max-width: 1230px) {
                width: 100%;
            }
        }
    }

    .rigth-info {
        ul {
            list-style: none;
            margin-right: 20px;

            li {
                display: inline-block;
                
                @media (max-width: 1230px) {
                    float: right;
                    margin-bottom: 20px;
                }

                button {
                    padding: 5px 10px;
                    width: 90px;
                    height: 30px;
                    cursor: pointer;
                }
            }
        }
    }
}
</style>