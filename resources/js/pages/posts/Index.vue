<script setup lang="ts">
import {
    Table,
    TableBody,
    TableCaption,
    TableCell,
    TableHead,
    TableHeader,
    TableRow,
} from '@/components/ui/table';
import AppLayout from '@/layouts/AppLayout.vue';
import { PostType, type BreadcrumbItem } from '@/types';
import { Head, Link, usePage } from '@inertiajs/vue3';
import { onMounted, watch } from 'vue';
import { toast } from 'vue-sonner';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Posts',
        href: 'posts',
    },
];

const props = defineProps<{ posts: PostType[] }>();

// interface Flash {
//     success?: string;
//     error?:string;
// }

onMounted(() => {
    watch(
        () => usePage().props.flash,
        (flash) => {
            if (flash.success) {
                toast.success(flash.success);
            }
        },
        { immediate: true },
    );
});
</script>

<template>
    <Head title="Posts" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        >
            <div class="flex justify-end">
                <Link
                    href="/posts/create"
                    class="btn-primary text-indigo-500 hover:text-indigo-600"
                >
                    Create Post
                </Link>
            </div>
            <div
                class="relative min-h-[100vh] flex-1 rounded-xl border border-sidebar-border/70 md:min-h-min dark:border-sidebar-border"
            >
                <Table>
                    <TableCaption>A list of your recent posts.</TableCaption>
                    <TableHeader>
                        <TableRow>
                            <TableHead class="w-[100px]"> ID </TableHead>
                            <TableHead class="w-[100px]"> Title </TableHead>
                            <TableHead>Content</TableHead>
                            <TableHead>Image</TableHead>
                            <TableHead class="text-right"> Actions </TableHead>
                        </TableRow>
                    </TableHeader>
                    <TableBody>
                        <TableRow v-for="post in posts" :key="post.id">
                            <TableCell class="font-medium">
                                {{ post.id }}
                            </TableCell>
                            <TableCell>{{ post.title }}</TableCell>
                            <TableCell>{{ post.content }}</TableCell>
                            <TableCell>
                                <img
                                    :src="`${post.image}`"
                                    alt="image"
                                    class="h-12 w-12 rounded object-cover"
                                />
                            </TableCell>
                            <TableCell class="flex justify-end gap-3">
                                    <Link
                                        :href="`/posts/${post.id}/edit`"
                                        class="text-indigo-500 cursor-pointer hover:text-indigo-600"
                                        >EDIT</Link
                                    >
                                    <Link
                                        :href="`/posts/${post.id}`"
                                        method="delete"
                                        as="button"
                                        class="text-red-500 cursor-pointer hover:text-red-600"
                                        >Delete</Link
                                    >
                            </TableCell>
                        </TableRow>
                    </TableBody>
                </Table>
            </div>
        </div>
    </AppLayout>
</template>
