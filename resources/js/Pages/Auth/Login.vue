<script setup>
import Checkbox from '@/Components/Checkbox.vue';
import GuestLayout from '@/Layouts/GuestLayout.vue';
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import TextInput from '@/Components/TextInput.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

defineProps({
    canResetPassword: {
        type: Boolean,
    },
    status: {
        type: String,
    },
});

const form = useForm({
    email: '',
    password: '',
    remember: false,
});

const submit = () => {
    form.post(route('login'), {
        onFinish: () => form.reset('password'),
    });
};
</script>

<template>
    <GuestLayout>
        <Head title="Log in" />

        <!-- Status -->
        <div v-if="status" class="mb-4 text-sm font-medium text-green-600">
            {{ status }}
        </div>

        <!-- Card title -->
        <div class="mb-6">
            <h2 class="text-xl font-bold text-gray-900" style="font-family: 'Poppins', sans-serif;">
                Welcome back
            </h2>
            <p class="text-sm text-gray-400 mt-1">Sign in to your account</p>
        </div>

        <form @submit.prevent="submit" class="space-y-4">

            <!-- Email -->
            <div>
                <InputLabel for="email" value="Email" class="text-sm font-semibold text-gray-700" />
                <TextInput
                    id="email"
                    type="email"
                    class="mt-1 block w-full rounded-xl border-gray-200 bg-gray-50 focus:border-green-500 focus:ring-green-500 focus:bg-white text-sm"
                    v-model="form.email"
                    required
                    autofocus
                    autocomplete="username"
                    placeholder="you@sortinx.com"
                />
                <InputError class="mt-1 text-xs" :message="form.errors.email" />
            </div>

            <!-- Password -->
            <div>
                <div class="flex items-center justify-between">
                    <InputLabel for="password" value="Password" class="text-sm font-semibold text-gray-700" />
                    <Link
                        v-if="canResetPassword"
                        :href="route('password.request')"
                        class="text-xs text-green-600 font-medium hover:underline"
                    >
                        Forgot password?
                    </Link>
                </div>
                <TextInput
                    id="password"
                    type="password"
                    class="mt-1 block w-full rounded-xl border-gray-200 bg-gray-50 focus:border-green-500 focus:ring-green-500 focus:bg-white text-sm"
                    v-model="form.password"
                    required
                    autocomplete="current-password"
                    placeholder="••••••••"
                />
                <InputError class="mt-1 text-xs" :message="form.errors.password" />
            </div>

            <!-- Remember me -->
            <div>
                <label class="flex items-center gap-2 cursor-pointer">
                    <Checkbox name="remember" v-model:checked="form.remember" class="rounded border-gray-300 text-green-600 focus:ring-green-500" />
                    <span class="text-sm text-gray-500">Remember me</span>
                </label>
            </div>

            <!-- Submit -->
            <div class="pt-2">
                <button
                    type="submit"
                    class="w-full bg-black hover:bg-green-700 text-green-600 font-semibold py-3 rounded-full transition duration-200 shadow-sm text-sm"
                    :class="{ 'opacity-50 cursor-not-allowed': form.processing }"
                    :disabled="form.processing"
                >
                    {{ form.processing ? 'Signing in...' : 'Login' }}
                </button>
            </div>

        </form>

        <!-- Register link -->
        <p class="mt-5 text-center text-sm text-gray-400">
            Don't have an account?
            <Link :href="route('register')" class="text-green-600 font-semibold hover:underline">
                Sign Up
            </Link>
        </p>

    </GuestLayout>
</template>