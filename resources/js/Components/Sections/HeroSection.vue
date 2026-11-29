<script setup lang="ts">
    import { onMounted, onUnmounted, reactive, ref } from 'vue';

    import 'swiper/css';
    import 'swiper/css/effect-fade';
    import 'swiper/css/navigation';
    import 'swiper/css/pagination';
    import { Autoplay, EffectFade, Navigation, Pagination } from 'swiper/modules';
    import { Swiper, SwiperSlide } from 'swiper/vue';

    import HeroSlideContent from '@/Components/Shared/HeroSlideContent.vue';

    const modules = [Autoplay, EffectFade, Navigation, Pagination];

    interface SlideImage {
        webp: string;
        png: string;
    }

    interface Slide {
        id: number;
        title: string;
        description: string;
        buttonText: string;
        route: string;
        color: string;
        images: SlideImage[];
    }

    const slides: Slide[] = [
        {
            id: 1,
            title: 'Свежесть фермерского утра',
            description:
                'Натуральное молоко, крафтовые сыры и домашнее масло с нашего пастбища — к вашему столу.',
            buttonText: 'В магазин',
            route: 'catalog.index',
            color: 'text-rancho-forest',
            images: Array.from({ length: 5 }, (_, i) => ({
                webp: `/images/hero/slide1/slide1lay${i + 1}.webp`,
                png: `/images/hero/slide1/slide1lay${i + 1}.png`,
            })),
        },
        {
            id: 2,
            title: 'Познакомьтесь с нашими жителями',
            description:
                'У каждого животного здесь есть имя, характер и своя история. Давайте знакомиться!',
            buttonText: 'К животным',
            route: 'animals.index',
            color: 'text-rancho-forest',
            images: Array.from({ length: 6 }, (_, i) => ({
                webp: `/images/hero/slide2/slide2lay${i + 1}.webp`,
                png: `/images/hero/slide2/slide2lay${i + 1}.png`,
            })),
        },
    ];

    // Загрузка изображений
    const loaded = reactive<Record<number, boolean>>({});

    function preloadImage(webp: string, png: string): Promise<void> {
        return new Promise((resolve) => {
            const fallback = () => {
                const img = new Image();

                img.onload = () => resolve();
                img.onerror = () => resolve();
                img.src = png;

                if (img.complete) {
                    resolve();
                }
            };

            const img = new Image();

            img.onload = () => resolve();
            img.onerror = fallback;
            img.src = webp;

            if (img.complete) {
                if (img.naturalWidth > 0) {
                    resolve();
                } else {
                    fallback();
                }
            }
        });
    }

    function markLoaded(id: number) {
        if (loaded[id]) return;

        requestAnimationFrame(() => {
            requestAnimationFrame(() => {
                loaded[id] = true;
            });
        });
    }

    // Параллакс
    const parallax = reactive({
        x: 0,
        y: 0,
    });

    const heroSection = ref<HTMLElement | null>(null);
    const scrollProgress = ref(0);

    let animationFrame = 0;

    function prefersReducedMotion() {
        return window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    }

    function handleScroll() {
        if (!heroSection.value || prefersReducedMotion()) return;

        const rect = heroSection.value.getBoundingClientRect();

        const distance =
            (window.innerHeight / 2 - (rect.top + rect.height / 2)) / window.innerHeight;

        scrollProgress.value = Math.max(-1, Math.min(1, distance));
    }

    function handleMouseMove(event: MouseEvent) {
        if (prefersReducedMotion()) return;

        const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();

        if (!rect.width || !rect.height) return;

        const x = (event.clientX - rect.left) / rect.width - 0.5;
        const y = (event.clientY - rect.top) / rect.height - 0.5;

        cancelAnimationFrame(animationFrame);

        animationFrame = requestAnimationFrame(() => {
            parallax.x = x;
            parallax.y = y;
        });
    }

    function resetParallax() {
        parallax.x = 0;
        parallax.y = 0;
    }

    onMounted(() => {
        slides.forEach((slide) => {
            Promise.all(slide.images.map(({ webp, png }) => preloadImage(webp, png))).then(() => {
                markLoaded(slide.id);
            });
        });

        window.addEventListener('scroll', handleScroll, { passive: true });
        window.addEventListener('resize', handleScroll);

        handleScroll();
    });

    onUnmounted(() => {
        cancelAnimationFrame(animationFrame);

        window.removeEventListener('scroll', handleScroll);
        window.removeEventListener('resize', handleScroll);
    });
</script>

<template>
    <AppContainer class="relative mt-4 py-4 sm:mt-0 lg:pb-8">
        <section
            ref="heroSection"
            class="relative w-full overflow-hidden md:aspect-[213/117]"
            aria-label="Популярные разделы сайта"
        >
            <swiper
                :modules="modules"
                :slides-per-view="1"
                effect="fade"
                :speed="1500"
                :loop="true"
                :pagination="{
                    el: '.custom-pagination',
                    clickable: true,
                }"
                :autoplay="{
                    delay: 5000,
                    disableOnInteraction: false,
                    pauseOnMouseEnter: true,
                }"
                class="h-full w-full"
            >
                <swiper-slide
                    v-for="slide in slides"
                    :key="slide.id"
                    role="group"
                    aria-roledescription="slide"
                    :aria-label="`Слайд ${slide.id} из ${slides.length}`"
                >
                    <div
                        class="relative h-full w-full"
                        @mousemove="handleMouseMove"
                        @mouseleave="resetParallax"
                    >
                        <!-- Контейнер параллакса -->
                        <div
                            class="relative mb-6 aspect-[213/117] w-full overflow-hidden rounded-xl sm:mb-0 md:absolute md:inset-0 md:h-full"
                        >
                            <!-- Skeleton -->
                            <div
                                v-if="!loaded[slide.id]"
                                class="hero-skeleton absolute inset-0 z-20"
                                aria-hidden="true"
                            />

                            <!-- Сцена параллакса -->
                            <div
                                class="parallax-scene absolute inset-0"
                                :class="{ 'scene-loaded': loaded[slide.id] }"
                            >
                                <picture
                                    v-for="(image, index) in slide.images"
                                    :key="image.webp"
                                    class="parallax-layer"
                                    :style="{
                                        zIndex: index + 1,
                                        transform: `
                                            translate3d(
                                                ${-parallax.x * (index + 1) * 8}px,
                                                ${-parallax.y * (index + 1) * 12 + scrollProgress * (index + 1) * 12}px,
                                                0
                                            )
                                        `,
                                    }"
                                >
                                    <source :srcset="image.webp" type="image/webp" />

                                    <img
                                        :src="image.png"
                                        alt=""
                                        aria-hidden="true"
                                        class="parallax-image"
                                    />
                                </picture>
                            </div>
                        </div>

                        <HeroSlideContent
                            :title="slide.title"
                            :description="slide.description"
                            :button-text="slide.buttonText"
                            :routeName="slide.route"
                            :title-color="slide.color"
                        />
                    </div>
                </swiper-slide>
            </swiper>
        </section>

        <div class="custom-pagination z-10 rounded-full py-2 lg:gap-4"></div>
    </AppContainer>
</template>

<style scoped>
    .custom-pagination {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 14px;
        padding: 30px 0;
        min-width: 80px;
        height: 32px;
    }

    .custom-pagination :deep(.swiper-pagination-bullet) {
        width: 10px;
        height: 10px;
        margin: 0;
        background-color: #393939;
        opacity: 0.5;
        border-radius: 9999px;
        transition:
            transform 0.3s ease,
            opacity 0.3s ease,
            background-color 0.3s ease;
        cursor: pointer;
    }

    .custom-pagination :deep(.swiper-pagination-bullet-active) {
        background-color: #d4a373;
        opacity: 1;
        transform: scale(1.3);
    }

    @media (max-width: 640px) {
        .custom-pagination :deep(.swiper-pagination-bullet) {
            width: 6px;
            height: 6px;
        }
    }

    /* Параллакс */
    .parallax-scene {
        position: absolute;
        inset: 0;
        overflow: hidden;
        opacity: 0;
        transition: opacity 700ms ease;
    }

    .parallax-scene.scene-loaded {
        opacity: 1;
    }

    .parallax-layer {
        position: absolute;
        inset: 0;
        display: block;
        width: 100%;
        height: 100%;
        pointer-events: none;
        user-select: none;
        will-change: transform;
        transition: transform 150ms ease-out;
    }

    .parallax-image {
        display: block;
        width: 100%;
        height: 100%;
        object-fit: contain;
        object-position: 50% 50%;
    }

    /* Skeleton */
    .hero-skeleton {
        background-color: #fcfaf5;
        background-image: linear-gradient(
            110deg,
            #fcfaf5 0%,
            #fcfaf5 35%,
            #f2ede0 50%,
            #fcfaf5 65%,
            #fcfaf5 100%
        );
        background-size: 200% 100%;
        animation: hero-shimmer 1.8s ease-in-out infinite;
    }

    @keyframes hero-shimmer {
        0% {
            background-position: 100% 0;
        }

        100% {
            background-position: -100% 0;
        }
    }

    /* Fade */
    :deep(.swiper-fade .swiper-slide) {
        opacity: 0 !important;
        transition: opacity 0.8s ease;
        pointer-events: none;
    }

    :deep(.swiper-fade .swiper-slide-active) {
        opacity: 1 !important;
        pointer-events: auto;
    }

    :deep(.swiper-wrapper) {
        transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1) !important;
    }

    @media (prefers-reduced-motion: reduce) {
        .hero-skeleton {
            animation: none;
            background-image: none;
        }

        .parallax-layer {
            transition: none;
            transform: none !important;
        }
    }
</style>
