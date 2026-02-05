<script lang="ts">
	import Button from '$lib/components/ui/button/button.svelte';
	import IconEraser from '@tabler/icons-svelte/icons/eraser';

	let displayArea = $state<string>('0');
	let currentValue = $state(false);

	const displayNumber = (num: string) => {
		if (currentValue) {
			displayArea = num;

			return;
		}
		displayArea = displayArea === '0' ? num : displayArea + num;
	};
	const displayOperator = (operator: string) => {
		if (displayArea === '0') {
			return displayArea;
		}

		const lastChar = displayArea.slice(-1);

		if (['+', '/', '*', '-', '%', '.'].includes(lastChar)) {
			displayArea = displayArea.slice(0, -1) + operator;
		} else {
			displayArea = displayArea + operator;
		}
	};

	const eraseValue = () => {
		displayArea = displayArea.length > 1 ? displayArea.slice(0, -1) : '0';
	};

	const clearArea = () => {
		displayArea = '0';
	};

	const calculate = () => {
		const result = eval(displayArea);
		displayArea = result.toString();
	};
</script>

<main class="flex min-h-screen items-center justify-center">
	<section class=" flex flex-col gap-3 rounded-2xl border border-black bg-gray-200 p-5">
		<div class="flex w-80 items-center justify-end rounded-[8px] border border-black bg-white p-2">
			<span class="z-0 overflow-hidden font-sans text-2xl font-bold">{displayArea}</span>
		</div>

		<div class="grid grid-cols-4 gap-3">
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={clearArea}>C</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={eraseValue}><IconEraser /></Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={() => displayOperator('%')}>%</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={() => displayOperator('/')}>/</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('7')}>7</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('8')}>8</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('9')}>9</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={() => displayOperator('*')}>X</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('4')}>4</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('5')}>5</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('6')}>6</Button
			>
			<Button
				class="active:scale-95text-amber-500 cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={() => displayOperator('-')}>-</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('1')}>1</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('2')}>2</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('3')}>3</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={() => displayOperator('+')}>+</Button
			>
			<Button
				class="col-span-2  cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayNumber('0')}>0</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 active:scale-95"
				onclick={() => displayOperator('.')}>.</Button
			>
			<Button
				class="cursor-pointer bg-gray-600 p-5 text-amber-500 active:scale-95"
				onclick={calculate}>=</Button
			>
		</div>
	</section>
</main>
