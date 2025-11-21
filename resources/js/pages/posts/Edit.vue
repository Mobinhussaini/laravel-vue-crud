<script setup lang="ts">
import InputError from '@/components/InputError.vue';
import Button from '@/components/ui/button/Button.vue';
import Input from '@/components/ui/input/Input.vue';
import Label from '@/components/ui/label/Label.vue';
import { Textarea } from '@/components/ui/textarea';
import AppLayout from '@/layouts/AppLayout.vue';
import { PostFormType, PostType, type BreadcrumbItem } from '@/types';
import { Head, useForm } from '@inertiajs/vue3';
import { ref } from 'vue';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Posts',
        href: '/posts',
    },
    {
        title: 'Edit Post',
        href: '/posts/create',
    },
];

const { currentPost } = defineProps<{
    currentPost: PostType;
}>();

const form = useForm<PostFormType>({
    title: currentPost.title,
    content: currentPost.content,
    image: null,
    _method: 'put',
});

const submit = () => {
    form.post('/posts/' + currentPost.id);
};

const imagePreview = ref<string | null>(null);

const handleImageInput = (e: Event) => {
    const target = e.target as HTMLInputElement;
    const file = target.files?.[0];
    if (file) {
        form.image = file;
        imagePreview.value = URL.createObjectURL(file);
    }
};
</script>

<template>
    <Head title="Update Post" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        >
            <div class="mx-auto rounded-xl bg-gray-100 p-12 shadow-xl">
                <form
                    @submit.prevent="submit"
                    class="flex flex-col gap-6"
                    enctype="multipart/form-data"
                >
                    <div class="mx-auto grid max-w-6xl gap-6">
                        <div class="grid gap-2">
                            <Label for="title">Title</Label>
                            <Input
                                id="title"
                                type="text"
                                name="title"
                                autofocus
                                :tabindex="1"
                                v-model="form.title"
                                autocomplete="title"
                                placeholder="Post title "
                            />
                            <InputError :message="form.errors.title" />
                        </div>
                        <div class="grid gap-2">
                            <Label for="content">Content</Label>
                            <Textarea
                                id="content"
                                name="content"
                                v-model="form.content"
                                class="bg-gray-100"
                                :tabindex="3"
                                placeholder="Write your post content here..."
                            />
                            <InputError :message="form.errors.content" />
                        </div>

                        <div class="grid gap-2">
                            <Label for="image">Image</Label>
                            <Input
                                id="image"
                                type="file"
                                name="image"
                                @change="handleImageInput"
                                :tabindex="2"
                            />
                            <div class="flex gap-x-3 mx-auto pt-6">
                                <img
                                    v-if="currentPost.image"
                                    :src="currentPost.image"
                                    :class="[imagePreview ? 'opacity-30' : '',  'h-12 w-12 rounded object-cover']"
                                />
                                <img
                                    v-if="imagePreview"
                                    :src="imagePreview"
                                    alt="Image"
                                    class="h-12 w-12 rounded object-cover"
                                />
                            </div>
                            <InputError :message="form.errors.image" />
                        </div>

                        <Button type="submit" :tabindex="4" class="mt-4 w-full">
                            Create
                        </Button>
                    </div>
                </form>
            </div>
        </div>
    </AppLayout>
</template>
