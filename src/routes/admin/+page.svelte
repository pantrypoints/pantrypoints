<script lang="ts">
	import { enhance } from '$app/forms';
	import { fly, scale } from 'svelte/transition';
	import { 
		Flower2, BicepsFlexed, Shield, LogOut, Users, TrendingUp, 
		Calendar, Search, Lock, Eye, EyeOff, Trash2, CheckSquare, Square,
		User, UserRound, Baby, UserRoundSearch, Download 
	} from 'lucide-svelte';
	import { t, getLocale } from '$lib/i18n';

	let { data, form } = $props();

	let loginSubmitting = $state(false);
	let showPassword = $state(false);
	let searchQuery = $state('');
	let selectedIds = $state<number[]>([]);

	let emailSort = $state<'none' | 'asc' | 'desc'>('none');
	let dateSort = $state<'none' | 'latest' | 'oldest'>('none');

	function emailDomain(email: string | null | undefined): string {
		if (!email) return '';
		const at = email.lastIndexOf('@');
		return at === -1 ? email.toLowerCase() : email.slice(at + 1).toLowerCase();
	}

	let filteredUsers = $derived.by(() => {
		const base = (data.users ?? []).filter((u) =>
			!searchQuery ||
			u.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
			u.email.toLowerCase().includes(searchQuery.toLowerCase()) ||
			(u.country ?? '').toLowerCase().includes(searchQuery.toLowerCase()) ||
			(u.city ?? '').toLowerCase().includes(searchQuery.toLowerCase()) ||
			(u.subj ?? '').toLowerCase().includes(searchQuery.toLowerCase())
		);

		const sorted = [...base];

		if (emailSort !== 'none') {
			sorted.sort((a, b) => {
				const da = emailDomain(a.email);
				const db = emailDomain(b.email);
				return emailSort === 'asc' ? da.localeCompare(db) : db.localeCompare(da);
			});
		} else if (dateSort !== 'none') {
			sorted.sort((a, b) => {
				const ta = new Date(a.createdAt).getTime();
				const tb = new Date(b.createdAt).getTime();
				return dateSort === 'latest' ? tb - ta : ta - tb;
			});
		}

		return sorted;
	});

	function toggleEmailSort() {
		emailSort = emailSort === 'none' ? 'asc' : emailSort === 'asc' ? 'desc' : 'none';
		if (emailSort !== 'none') dateSort = 'none';
	}

	function toggleDateSort() {
		dateSort = dateSort === 'none' ? 'latest' : dateSort === 'latest' ? 'oldest' : 'none';
		if (dateSort !== 'none') emailSort = 'none';
	}

	function sortIcon(active: boolean, dir: 'asc' | 'desc' | 'latest' | 'oldest' | 'none'): string {
		if (!active) return '↕';
		return dir === 'asc' || dir === 'oldest' ? '↑' : '↓';
	}

	function toggleSelect(id: number) {
		if (selectedIds.includes(id)) {
			selectedIds = selectedIds.filter(i => i !== id);
		} else {
			selectedIds = [...selectedIds, id];
		}
	}

	function toggleAll() {
		if (selectedIds.length === filteredUsers.length && filteredUsers.length > 0) {
			selectedIds = [];
		} else {
			selectedIds = filteredUsers.map(u => u.id);
		}
	}

	function formatDate(dateStr: string): string {
		try {
			return new Date(dateStr).toLocaleDateString(
				getLocale() === 'zh' ? 'zh-CN' : 'en-US',
				{ year: 'numeric', month: 'short', day: 'numeric' }
			);
		} catch {
			return dateStr;
		}
	}

	function getGenderColor(gender: string | null | undefined, age: number | null | undefined): string {
		if (gender === 'male') {
			if (!age) return 'linear-gradient(135deg, #3c95d3, #2a7ab8)';
			if (age <= 19) return 'linear-gradient(135deg, #4aa3e0, #3c95d3)';
			if (age <= 39) return 'linear-gradient(135deg, #3c95d3, #2a7ab8)';
			if (age <= 59) return 'linear-gradient(135deg, #2a7ab8, #1a5a8a)';
			return 'linear-gradient(135deg, #1a5a8a, #0f3a5a)';
		} else if (gender === 'female') {
			if (!age) return 'linear-gradient(135deg, #FF69B4, #FF1493)';
			if (age <= 19) return 'linear-gradient(135deg, #FFB6C1, #FF69B4)';
			if (age <= 39) return 'linear-gradient(135deg, #FF69B4, #FF1493)';
			if (age <= 59) return 'linear-gradient(135deg, #FF1493, #DB7093)';
			return 'linear-gradient(135deg, #DB7093, #C71585)';
		}
		return 'linear-gradient(135deg, #94a3b8, #64748b)';
	}

	function truncateMsg(msg: string | null | undefined): string {
		if (!msg) return '—';
		const text = String(msg);
		if (text.length <= 100) return text;
		const first = text.slice(0, 50);
		const last = text.slice(-50);
		return `${first} … ${last}`;
	}

	function scrollToTop() {
		window.scrollTo({ top: 0, behavior: 'smooth' });
	}

	function downloadAsCSV() {
		const usersToExport = selectedIds.length > 0 
			? filteredUsers.filter(u => selectedIds.includes(u.id))
			: filteredUsers;

		if (usersToExport.length === 0) {
			alert('No users to export');
			return;
		}

		const headers = ['ID','Name','Email','Phone','Country','City','Gender','Age','Source','Subject','Message','Language','Created At'];

		const rows = usersToExport.map(user => [
			user.id,
			`"${user.name.replace(/"/g, '""')}"`,
			user.email,
			user.phone || '',
			user.country || '',
			user.city || '',
			user.gender || '',
			user.age || '',
			user.source || '',
			`"${(user.subj || '').replace(/"/g, '""')}"`,
			`"${(user.msg || '').replace(/"/g, '""')}"`,
			user.lang || 'en',
			user.createdAt
		]);

		const csvContent = [headers.join(','), ...rows.map(row => row.join(','))].join('\n');
		const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' });
		const link = document.createElement('a');
		const url = URL.createObjectURL(blob);
		link.setAttribute('href', url);
		const date = new Date().toISOString().split('T')[0];
		const suffix = selectedIds.length > 0 ? `selected_${selectedIds.length}` : 'all';
		link.setAttribute('download', `registrations_${date}_${suffix}.csv`);
		document.body.appendChild(link);
		link.click();
		document.body.removeChild(link);
		URL.revokeObjectURL(url);
	}
</script>

<svelte:head>
	<title>{t('admin_title')} — Pantrypoints</title>
</svelte:head>

<div class="page-transition min-h-screen bg-slate-50 dark:bg-slate-900">
	{#if !data.isAuthenticated}
		<div class="flex min-h-screen items-center justify-center px-4 py-16">
			<div in:scale={{ start: 0.95, duration: 400 }} class="w-full max-w-sm rounded-2xl border border-slate-100 bg-white p-8 shadow-xl dark:border-slate-700 dark:bg-slate-800">
				<div class="mb-8 text-center">
					<div class="mx-auto mb-4 flex h-14 w-14 items-center justify-center rounded-2xl" style="background: linear-gradient(135deg, #3c95d3, #2a7ab8)">
						<Shield size={24} class="text-white" />
					</div>
					<h1 class="font-display text-2xl font-bold text-slate-900 dark:text-white">{t('admin_login_title')}</h1>
				</div>

				<form method="POST" action="?/login" use:enhance={() => { loginSubmitting = true; return async ({ update }) => { loginSubmitting = false; await update(); }; }}>
					<div class="space-y-4">
						<div>
							<label class="mb-1.5 block text-sm font-medium text-slate-700 dark:text-slate-300" for="password">{t('admin_password_label')}</label>
							<div class="relative">
								<Lock size={15} class="absolute top-1/2 left-3.5 -translate-y-1/2 text-slate-400" />
								<input id="password" name="password" type={showPassword ? 'text' : 'password'} required class="w-full rounded-xl border border-slate-200 bg-white py-2.5 pl-10 pr-10 text-sm focus:border-brand-blue focus:outline-none dark:border-slate-700 dark:bg-slate-900 dark:text-white" />
								<button type="button" onclick={() => (showPassword = !showPassword)} class="absolute top-1/2 right-3 -translate-y-1/2 text-slate-400">
									{#if showPassword}<EyeOff size={15} />{:else}<Eye size={15} />{/if}
								</button>
							</div>
						</div>
						<button type="submit" disabled={loginSubmitting} class="w-full rounded-xl py-3 text-sm font-semibold text-white transition-opacity disabled:opacity-60" style="background: linear-gradient(135deg, #3c95d3, #2a7ab8)">
							{loginSubmitting ? '...' : t('admin_login_btn')}
						</button>
					</div>
				</form>
			</div>
		</div>
	{:else}
		<div class="w-full px-4 py-10 sm:px-6 lg:px-8">
			<!-- Sticky combined bar: Admin Dashboard + Registered Users -->
			<div class="sticky top-0 z-40 -mx-4 mb-6 border-b border-slate-100 bg-slate-50/95 px-4 py-3 backdrop-blur dark:border-slate-700 dark:bg-slate-900/95 sm:-mx-6 sm:px-6 lg:-mx-8 lg:px-8">
				<div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
					<!-- Left: Admin Dashboard title -->
					<div class="flex items-center gap-4">
						<div>
							<h1 class="font-display text-2xl font-extrabold text-slate-900 dark:text-white">{t('admin_title')}</h1>
							<p class="text-xs text-slate-500">Pantrypoints Admin Hub</p>
						</div>
						<span class="hidden h-8 w-px bg-slate-200 dark:bg-slate-700 sm:block"></span>
						<h2 class="font-display font-bold text-slate-900 dark:text-white">{t('admin_users_title')}</h2>
						{#if selectedIds.length > 0}
							<form method="POST" action="?/delete" use:enhance={() => { return async ({ update }) => { selectedIds = []; await update(); }; }}>
								{#each selectedIds as id}<input type="hidden" name="ids" value={id} />{/each}
								<button type="submit" class="flex items-center gap-1.5 rounded-lg bg-red-50 px-3 py-1.5 text-xs font-bold text-red-600 transition-colors hover:bg-red-600 hover:text-white dark:bg-red-900/20">
									<Trash2 size={14} /> Delete {selectedIds.length}
								</button>
							</form>
						{/if}
					</div>

					<!-- Right: search + download + logout -->
					<div class="flex flex-wrap items-center gap-2">
						<div class="relative w-full max-w-xs sm:w-64">
							<Search size={14} class="absolute top-1/2 left-3 -translate-y-1/2 text-slate-400" />
							<input type="search" bind:value={searchQuery} placeholder={t('admin_search_placeholder')} class="w-full rounded-lg border border-slate-200 py-1.5 pl-8 pr-3 text-sm focus:border-brand-blue focus:outline-none dark:border-slate-700 dark:bg-slate-900 dark:text-white" />
						</div>
						<button onclick={downloadAsCSV} disabled={filteredUsers.length === 0} class="flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm font-medium text-slate-600 transition-all hover:bg-brand-blue hover:text-white hover:border-brand-blue disabled:opacity-50 disabled:cursor-not-allowed dark:border-slate-700 dark:bg-slate-800 dark:text-slate-300">
							<Download size={15} />
							{selectedIds.length > 0 ? `Selected (${selectedIds.length})` : 'CSV'}
						</button>
						<form method="POST" action="?/logout">
							<button type="submit" class="flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-3 py-2 text-sm font-medium text-slate-600 transition-colors hover:text-red-500 dark:border-slate-700 dark:bg-slate-800 dark:text-slate-300">
								<LogOut size={15} /> {t('admin_logout')}
							</button>
						</form>
					</div>
				</div>
			</div>

			<!-- Users card -->
			<div in:fly={{ y: 20, duration: 400, delay: 200 }} class="overflow-hidden rounded-2xl border border-slate-100 bg-white shadow-sm dark:border-slate-700 dark:bg-slate-800">
				{#if filteredUsers.length === 0}
					<div class="py-16 text-center text-slate-400">
						<Users size={36} class="mx-auto mb-3 opacity-40" />
						<p class="text-sm">{searchQuery ? t('admin_no_results') : t('admin_no_users')}</p>
					</div>
				{:else}
					<div class="overflow-x-auto">
						<table class="w-full text-sm">
							<thead class="bg-slate-50 text-xs font-medium uppercase tracking-wide text-slate-500 dark:bg-slate-900/50 dark:text-slate-400">
								<tr>
									<th class="w-12 px-6 py-3">
										<button type="button" onclick={toggleAll} class="text-slate-400 hover:text-brand-blue">
											{#if selectedIds.length === filteredUsers.length && filteredUsers.length > 0}
												<CheckSquare size={18} class="text-brand-blue" />
											{:else}
												<Square size={18} />
											{/if}
										</button>
									</th>
									<th class="px-6 py-3 text-left">{t('admin_col_name')}</th>
									<th class="px-6 py-3 text-left">
										<button
											type="button"
											onclick={toggleEmailSort}
											class="inline-flex items-center gap-1 uppercase tracking-wide transition-colors hover:text-brand-blue"
											title="Sort by email domain (e.g. gmail.com, hotmail.com)"
										>
											{t('admin_col_email')}
											<span class="text-[10px] font-bold {emailSort !== 'none' ? 'text-brand-blue' : 'text-slate-400'}">
												{sortIcon(emailSort !== 'none', emailSort === 'none' ? 'none' : emailSort)}
											</span>
										</button>
									</th>
									<th class="px-6 py-3 text-left">Message</th>
									<th class="px-6 py-3 text-left">Source</th>
									<th class="px-6 py-3 text-left">{t('phone')}</th>
									<th class="px-6 py-3 text-left">{t('country')}</th>
									<th class="px-6 py-3 text-left">{t('city')}</th>
									<th class="px-6 py-3 text-left">{t('age')}</th>
									<th class="px-6 py-3 text-left">Subject</th>
									<th class="px-6 py-3 text-left">Lang</th>
									<th class="px-6 py-3 text-left">
										<button
											type="button"
											onclick={toggleDateSort}
											class="inline-flex items-center gap-1 uppercase tracking-wide transition-colors hover:text-brand-blue"
											title="Sort by registration date"
										>
											Date
											<span class="text-[10px] font-bold {dateSort !== 'none' ? 'text-brand-blue' : 'text-slate-400'}">
												{sortIcon(dateSort !== 'none', dateSort === 'none' ? 'none' : dateSort)}
											</span>
										</button>
									</th>
								</tr>
							</thead>
							<tbody class="divide-y divide-slate-50 dark:divide-slate-700">
								{#each filteredUsers as user (user.id)}
									<tr class="transition-colors {selectedIds.includes(user.id) ? 'bg-blue-50/50 dark:bg-blue-900/20' : 'hover:bg-slate-50 dark:hover:bg-slate-700/50'}">
										<td class="px-6 py-3.5">
											<button type="button" onclick={() => toggleSelect(user.id)} class="text-slate-400">
												{#if selectedIds.includes(user.id)}
													<CheckSquare size={18} class="text-brand-blue" />
												{:else}
													<Square size={18} />
												{/if}
											</button>
										</td>
										<td class="px-6 py-3.5">
											<div class="flex items-center gap-2.5">
												<div class="flex h-8 w-8 items-center justify-center rounded-full text-white" style="background: {getGenderColor(user.gender, user.age)}">
													{#if user.gender === 'male'}<BicepsFlexed size={14} />{:else if user.gender === 'female'}<Flower2 size={14} />{:else}<UserRoundSearch size={14} />{/if}
												</div>
												<span class="font-medium text-slate-900 dark:text-white">{user.name}</span>
											</div>
										</td>
										<td class="px-6 py-3.5 text-slate-600 dark:text-slate-400">{user.email}</td>
										<td class="px-6 py-3.5 text-slate-500">
											<span class="block max-w-xs whitespace-pre-wrap break-words" title={user.msg ?? ''}>
												{truncateMsg(user.msg)}
											</span>
										</td>
										<td class="px-6 py-3.5 text-slate-500">{user.source ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.phone ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.country ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.city ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.age ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.subj ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-500">{user.lang ?? '—'}</td>
										<td class="px-6 py-3.5 text-slate-400">
											<span class="flex items-center gap-1.5"><Calendar size={12} /> {formatDate(user.createdAt)}</span>
										</td>
									</tr>
								{/each}
							</tbody>
						</table>
					</div>
					<div class="border-t border-slate-100 px-6 py-3 text-right text-xs text-slate-400 dark:border-slate-700">
						{filteredUsers.length} {t('admin_records')}
					</div>
				{/if}
			</div>
		</div>
	{/if}

	<!-- Scroll to top button (lower left) -->
	<button
		type="button"
		onclick={scrollToTop}
		aria-label="Scroll to top"
		class="fixed bottom-6 left-6 z-50 flex h-11 w-11 items-center justify-center rounded-full border border-slate-200 bg-white text-slate-600 shadow-lg transition-all hover:bg-brand-blue hover:text-white hover:border-brand-blue dark:border-slate-700 dark:bg-slate-800 dark:text-slate-300"
	>
		<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<path d="m18 15-6-6-6 6"/>
		</svg>
	</button>
</div>
