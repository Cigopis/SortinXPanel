<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';
import Modal from '@/Components/Modal.vue';
import { onMounted, ref } from 'vue';

const showModal = ref(false);
onMounted(() => {
    showModal.value = true
})
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout>
        <template #header>
            <h2
                class="text-xl font-semibold leading-tight text-gray-800"
            >
                Dashboard
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div
                    class="overflow-hidden bg-white shadow-sm sm:rounded-lg"
                >
                    <Modal :show="showModal" @close="showModal = false" maxWidth="md">
                        <div class="p-6 text-center">

                            <!-- 8bit Animated Icon -->
                            <div class="flex justify-center mb-6">
                                <div class="pixel-pop">
                                    <svg
                                        class="w-20 h-20"
                                        viewBox="0 0 24 24"
                                        fill="currentColor"
                                    >
                                        <!-- Pixel style check -->
                                        <rect x="4" y="12" width="4" height="4"/>
                                        <rect x="8" y="16" width="4" height="4"/>
                                        <rect x="12" y="12" width="4" height="4"/>
                                        <rect x="16" y="8" width="4" height="4"/>
                                    </svg>
                                </div>
                            </div>

                            <h3 class="text-lg font-semibold text-gray-800 mb-4">
                                Login Successful
                            </h3>

                            <p class="text-gray-600 mb-6">
                                You're logged in!
                            </p>

                            <button
                                @click="showModal = false"
                                class="px-4 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition"
                            >
                                Close
                            </button>
                        </div>
                    </Modal>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
