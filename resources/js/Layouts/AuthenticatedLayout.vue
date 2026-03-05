<script setup>
import { ref, onMounted } from 'vue'
import { Link } from '@inertiajs/vue3'

const showingNavigationDropdown = ref(false)
const darkMode = ref(false)
const sidebarOpen = ref(false)

onMounted(() => {
    darkMode.value = localStorage.getItem('dark') === 'true'
    if (darkMode.value) {
        document.documentElement.classList.add('dark')
    }
})

const toggleDark = () => {
    darkMode.value = !darkMode.value
    localStorage.setItem('dark', darkMode.value)
    document.documentElement.classList.toggle('dark')
}
</script>

<template>
<div class="min-h-screen flex bg-gray-100 dark:bg-gray-900">

    <!-- Mobile Sidebar -->
    <transition
        enter-active-class="transition duration-300 ease-out"
        enter-from-class="-translate-x-full"
        enter-to-class="translate-x-0"
        leave-active-class="transition duration-200 ease-in"
        leave-from-class="translate-x-0"
        leave-to-class="-translate-x-full"
    >
        <div
            v-if="sidebarOpen"
            class="fixed inset-0 z-50 flex md:hidden"
        >
            <!-- Overlay -->
            <div
                class="fixed inset-0"
                @click="sidebarOpen = false"
            ></div>

            <!-- Sidebar -->
            <aside class="relative w-64 bg-white dark:bg-gray-800 shadow-lg flex flex-col">
                <div class="h-16 flex items-center justify-between px-6 font-bold text-lg text-gray-800 dark:text-white">
                    <div class="logo-dashboard">
                        <img src="/images/logo.svg" alt="SortinX" class="h-12 w-auto" />
                    </div>
                    <!-- Close Button -->
                    <button @click="sidebarOpen = false">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                                d="M6 18L18 6M6 6l12 12" />
                        </svg>
                    </button>
                </div>

                <nav class="flex-1 px-4 py-6 space-y-2">
                    <Link
                        :href="route('dashboard')"
                        class="block px-4 py-2 rounded-lg text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-700"
                        @click="sidebarOpen = false"
                    >
                        Dashboard
                    </Link>

                    <Link
                        href="#"
                        class="block px-4 py-2 rounded-lg text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-700"
                        @click="sidebarOpen = false"
                    >
                        Products
                    </Link>
                </nav>
            </aside>
        </div>
    </transition>

    <!-- Sidebar -->
    <aside class="w-64 bg-white dark:bg-gray-800 shadow-lg hidden md:flex flex-col">
        <div class="logo-dashboard">
            <img src="/images/logo.svg" alt="SortinX" class="h-12 w-auto" />
        </div>

        <nav class="flex-1 px-4 py-6 space-y-2">
            <Link
                :href="route('dashboard')"
                class="block px-4 py-2 rounded-lg text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-700"
            >
                Dashboard
            </Link>

            <Link
                href="#"
                class="block px-4 py-2 rounded-lg text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-700"
            >
                Products
            </Link>
        </nav>
    </aside>

    <!-- Main Content -->
    <div class="flex-1 flex flex-col">

        <header class="h-16 bg-white dark:bg-gray-800 shadow flex items-center justify-between px-6">

            <div class="flex items-center space-x-4">
                <!-- Hamburger (mobile only) -->
                <button
                    @click="sidebarOpen = true"
                    class="md:hidden text-gray-700 dark:text-gray-200"
                >
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M4 6h16M4 12h16M4 18h16" />
                    </svg>
                </button>

                <div class="text-lg font-semibold text-gray-800 dark:text-white">
                    Dashboard
                </div>
            </div>

            <!-- User Dropdown -->
            <div class="relative">
                <button
                    @click="showingNavigationDropdown = !showingNavigationDropdown"
                    class="flex items-center space-x-2 text-gray-700 dark:text-gray-200"
                >
                    <span>{{ $page.props.auth.user.name }}</span>

                    <!-- Arrow Icon -->
                    <svg
                        class="w-4 h-4 transition-transform duration-200"
                        :class="{ 'rotate-180': showingNavigationDropdown }"
                        fill="none"
                        stroke="currentColor"
                        viewBox="0 0 24 24"
                    >
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                            d="M19 9l-7 7-7-7" />
                    </svg>
                </button>

                <div
                    v-if="showingNavigationDropdown"
                    class="absolute right-0 mt-2 w-56 bg-white dark:bg-gray-700 rounded-xl shadow-lg py-3"
                >
                    <!-- Dark Mode Toggle -->
                    <div class="flex items-center justify-between px-4 py-2">
                        <span class="text-sm text-gray-700 dark:text-gray-200">
                            Dark Mode
                        </span>

                        <button
                            @click="toggleDark"
                            class="relative inline-flex h-6 w-11 items-center rounded-full transition-colors duration-300"
                            :class="darkMode ? 'bg-indigo-600' : 'bg-gray-300 dark:bg-gray-600'"
                        >
                            <span
                                class="inline-block h-4 w-4 transform rounded-full bg-white transition-transform duration-300"
                                :class="darkMode ? 'translate-x-6' : 'translate-x-1'"
                            />
                        </button>
                    </div>

                    <div class="border-t border-gray-200 dark:border-gray-600 my-2"></div>

                    <Link
                        :href="route('profile.edit')"
                        class="block px-4 py-2 text-sm text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-600"
                    >
                        Profile
                    </Link>

                    <Link
                        :href="route('logout')"
                        method="post"
                        as="button"
                        class="w-full text-left px-4 py-2 text-sm text-red-600 hover:bg-gray-100 dark:hover:bg-gray-600"
                    >
                        Log Out
                    </Link>
                </div>
            </div>
        </header>

        <!-- Page Content -->
        <main class="flex-1 p-6 text-gray-800 dark:text-gray-100">
            <slot />
        </main>

    </div>
</div>
</template>