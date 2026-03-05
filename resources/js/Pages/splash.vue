<script setup>
import { Head, Link } from '@inertiajs/vue3'
</script>

<template>
    <Head title="Welcome" />

    <div class="min-h-screen bg-white flex items-center justify-center px-6">
        <div class="w-full max-w-md text-center">

            <div class="logo">
                <img src="/images/logo.svg" alt="SortinX" class="h-16 w-auto" />
                <p class="tagline">Powering Intelligent Data Discovery</p>
            </div>
                
        


            <!-- Illustration -->
            <div class="illustration-wrapper">
                <img src="/images/download.png" alt="Splash" class="illustration-img" />
            </div>

            <!-- Description -->
            <p class="welcome-description">
                Start managing and searching data efficiently.
            </p>

            <!-- Buttons -->
            <div class="btn-group">
                <Link :href="route('login')" class="btn-primary">Login</Link>
                <Link :href="route('register')" class="btn-outline">Sign Up</Link>
            </div>

        </div>
    </div>
</template>