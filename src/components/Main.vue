<template>
     <div class="main">
        <main>
            <h2>Новости</h2>
            <div class="blocks">
                <div>
                    <img src="img/unrile.png" alt="unrile">
                    <h3>Сравнение движков: Unreal Engine 4 против Unity 5</h3>
                    <p>Выбрать движок дело не простое, а
                        особенно когда оба очень хороши. В
                        статье мы проведем сравнение двух
                        движок программ и выясним какой
                        Вам! использовать именно</p>
                    <button>Читать далее</button>
                </div>
                <div>
                    <img src="img/womens.png" alt="7_womens">
                    <h3>7 девушек айтишниц из
                        фильмов и сериалов</h3>
                    <p>Много ли вы знаете фильмов и
                        сериалов, где главные персонажи
                        это девушки программисты? Мы
                        подобрали 7 фильмов с такой
                        концепцией.</p>
                    <button>Читать далее</button>
                </div>
                <div>
                    <img src="img/web.png" alt="web">
                    <h3>11 полезных инструментов для
                        веб-разработчика</h3>
                    <p>Разработчики постоянно пытаются
                        сделать свою жизнь проще или
                        расширить собственные
                        возможности. Мы подготовили 11
                        инструментов, которые это
                        обеспечат.</p>
                    <button>Читать далее</button>
                </div>
                <div>
                    <img src="img/deep.png" alt="dep_learning">
                    <h3>Что такое Deep Learning? Как
                        работает глубокое обучение?</h3>
                    <p>Как работает глубокое обучение и
                        что оно из себя представляет? В
                        ходе статьи мы расскажем про Deep
                        Learning и разберемся с его
                        ключевыми понятиями.</p>
                    <button>Читать далее</button>
                </div>
                 <AnimatePresence :initial="false">
                     <Motion
                         v-for="(el, index) in visibleNews"
                         :key="el.id"
                         tag="div"
                         class="news-card"
                         :initial="{ opacity: 0, y: 50 }"
                         :animate="el.animate"
                         :transition="{ duration: 0.5 }"
                         :exit="{ opacity: 0, scale: 0 }"
                         >
                         <img :src="el.foto" :alt="el.title" />
                         <h3>{{ el.title }}</h3>
                         <p>{{ el.intro }}</p>
                         <button>Читать далее</button>
                     </Motion>
                 </AnimatePresence>
            </div>
            <button v-if="visibleCount < articles.length" @click="loadMore" class="more">Подгрузить больше</button>
            <Motion v-if="visibleCount == articles.length" @click="hide" :whilePress="{ y: 1 }" as="button" class="more">Скрыть статьи</Motion>
        </main>
        <aside>
            <h2>Анонсы</h2>
            <div>
                <p>Etiam porta sem malesuada magna mollis
                    euismod. Cras mattis consectetur purus sit
                    amet fermentum. Aenean lacinia bibendum
                    nulla sed consectetur.</p>
            </div>
            <div>
                <img src="img/android.png" alt="android">
                <p>Etiam porta sem malesuada magna mollis
                    euismod. Cras mattis consectetur purus sit
                    amet fermentum. Aenean lacinia bibendum
                    nulla sed consectetur.</p>
                <button>Читать далее</button>
            </div>
        </aside>
    </div>
</template>

<script>
    import {AnimatePresence, Motion} from "motion-v"
    export default {
        components: {
            Motion, AnimatePresence
        },
        data() {
            return {
                'visibleCount': 0,
                'articles': [
                    {
                        'id': 1,
	                    'foto': 'https://itproger.com/img/news/1517501131.jpg',
	                    'title': 'Устаревшие языки, которые уже не стоит изучать',
	                    'intro': 'Есть много ЯП, которые уже отжили свое, но их все равно продолжают изучать. В этой статье мы расскажем про 5 языков, которые уже точно не стоит изучать, хотя многие до сих пор делают это.'
                    },
                    {
                        'id': 2,
                        'foto': 'https://itproger.com/img/news/1516366532.jpg',
                        'title': '10 самых популярных сайтов написанных на Django', 
                        'intro': 'Django набирает популярность и многие крупные компании используют его для создания веб проектов. Мы подобрали 10 популярных сайтов, написанных на Django.'
                    },
                    {
                        'id': 3,
	                    'foto': 'https://itproger.com/img/news/1517501131.jpg',
	                    'title': 'Устаревшие языки, которые уже не стоит изучать',
	                    'intro': 'Есть много ЯП, которые уже отжили свое, но их все равно продолжают изучать. В этой статье мы расскажем про 5 языков, которые уже точно не стоит изучать, хотя многие до сих пор делают это.'
                    },
                    {
                        'id': 4,
                        'foto': 'https://itproger.com/img/news/1516366532.jpg',
                        'title': '10 самых популярных сайтов написанных на Django', 
                        'intro': 'Django набирает популярность и многие крупные компании используют его для создания веб проектов. Мы подобрали 10 популярных сайтов, написанных на Django.'
                    },
                    {
                        'id': 5,
	                    'foto': 'https://itproger.com/img/news/1517501131.jpg',
	                    'title': 'Устаревшие языки, которые уже не стоит изучать',
	                    'intro': 'Есть много ЯП, которые уже отжили свое, но их все равно продолжают изучать. В этой статье мы расскажем про 5 языков, которые уже точно не стоит изучать, хотя многие до сих пор делают это.'
                    },
                    {
                        'id': 6,
                        'foto': 'https://itproger.com/img/news/1516366532.jpg',
                        'title': '10 самых популярных сайтов написанных на Django', 
                        'intro': 'Django набирает популярность и многие крупные компании используют его для создания веб проектов. Мы подобрали 10 популярных сайтов, написанных на Django.'
                    },
                    {
                        'id': 7,
	                    'foto': 'https://itproger.com/img/news/1517501131.jpg',
	                    'title': 'Устаревшие языки, которые уже не стоит изучать',
	                    'intro': 'Есть много ЯП, которые уже отжили свое, но их все равно продолжают изучать. В этой статье мы расскажем про 5 языков, которые уже точно не стоит изучать, хотя многие до сих пор делают это.'
                    },
                    {
                        'id': 8,
                        'foto': 'https://itproger.com/img/news/1516366532.jpg',
                        'title': '10 самых популярных сайтов написанных на Django', 
                        'intro': 'Django набирает популярность и многие крупные компании используют его для создания веб проектов. Мы подобрали 10 популярных сайтов, написанных на Django.'
                    }
                ]
            }
        },
        computed: {
            visibleNews() {
                return this.articles
                .slice(0, this.visibleCount)
                .map(article => ({ ...article, animate: { opacity: 1, y: 0 } }))
            }
        },

        methods: {
            loadMore() {
                this.visibleCount += 4
            },
            hide() {
                this.visibleCount = 0
            }
        }
    }
</script>

<style lang="scss" scoped>

$mainColor: #932228;
$borderColor: #DBDBDB;

.main {
    display: flex;
    margin-bottom: 80px;

    @media (max-width: 1024px) {
        flex-direction: column;
    }

    @media (min-width: 769px) {
        width: 80%;
        margin: 20px auto;
    }

    @media (max-width: 768px) {
        width: 100%;
        margin: 20px auto;
    }

    main {

        @media (min-width: 1024px) {
            width: 70%;
        }

        @media (max-width: 1024px) {
            width: 100%;
        }


        h2 {
            font-size: 1.5em;
            font-weight: 600;
            margin-bottom: 10px;

            @media (max-width: 768px) {
                margin-left: 20px;
            }
        }

        .more {
            margin-top: 20px;
            padding: 10px 12px;
            font-size: 0.9em;
            border: 0;
            background: #DD163D;
            color: #fff;
            border-radius: 5px;
            cursor: pointer;
            transition: all 500ms ease;

            @media (min-width: 1024px) {
                margin-left: 33%;
                margin-bottom: 30px;
            }

            @media (max-width: 1024px){
                display: block;
                margin: 20px auto;
            }

            &:hover {
                transform: scale(1.1);
                }
        }

        .blocks {
            display: flex;
            flex-wrap: wrap;
            row-gap: 30px;

            @media (min-width: 1024px) {
                column-gap: 30px;
            }

            @media (max-width: 1024px) and (min-width: 769px) {
                justify-content: space-between;
            }

            @media (max-width: 768px) {
                justify-content: space-around;
            }

            >div {
                border: 1px solid $borderColor;
                overflow: hidden;
                // height: 420px;
                // position: relative;
                border-radius: 5px;
                display: flex;
                flex-direction: column;
                padding-bottom: 10px;

                @media (min-width: 1024px) {
                    width: 40%;
                }

                @media (max-width: 1024px) and (min-width: 600px) {
                    width: 45%;
                }

                @media (max-width: 600px) {
                    width: 90%;
                    margin: 5px auto;
                }

                img {
                    width: 100%;
                }

                h3 {
                    padding: 10px 20px;
                    font-weight: 500;
                }

                p {
                    padding: 8px 20px;
                    width: 80%;
                    line-height: 25px;
                }

                button {
                    padding: 10px 12px;
                    font-size: 0.9em;
                    // position: relative;
                    width: 150px;
                    margin-left: 20px;
                    border: 0;
                    bottom: 0;
                    background: #FFB908;
                    color: #000;
                    border-radius: 5px;
                    cursor: pointer;
                    transition: all 500ms ease;

                    &:hover {
                        transform: scale(1.1);
                    }
                }
            }
        }

    }

    aside {
        @media (min-width: 1024px) {
            width: 30%;
        }
        @media (max-width: 1024px) {
            width: 90%;
            margin: 50px auto;
        }

        h2 {
            font-size: 1.5em;
            font-weight: 600;
            margin-bottom: 10px;
        }

        div:first-of-type {
            background: #fff;
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 20px;
            border: 1px solid $borderColor;

            p {
                line-height: 25px;
            }
        }

        div:last-of-type {
            background: #1698AE;
            padding: 20px;
            border-radius: 5px;
            margin-bottom: 20px;
            border: 1px solid $borderColor;

            img {
                border: 3px solid #fff;
                margin-bottom: 15px;
                width: 100%;
            }

            p {
                line-height: 25px;
            }

            button {
                padding: 10px 12px;
                font-size: 0.9em;
                margin-top: 10px;
                border: 0;
                background: #fff;
                color: #000;
                border-radius: 5px;
                cursor: pointer;
                transition: all 500ms ease;

                &:hover {
                    transform: scale(1.1);
                }
            }
        }
    }
}
</style>