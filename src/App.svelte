<script>
import { pow, sqrt, divide } from 'mathjs';
import { onMount, onDestroy } from 'svelte';



  let b = '0';
  let resultValue = '';


function handleKey(event) {
  const key = event.key;


  if (/[0-9.]/.test(key)) {
    happen(key);
  }

  else if (['+', '-', '*', '/'].includes(key)) {

    if (key === '*') happen('×');
    else if (key === '/') happen('÷');
    else happen(key);
  }
  
  else if (key === 'Enter' || key === '=') {
    resulty();
  }

  else if (key === 'Backspace') {
    if (b.length > 1) b = b.slice(0, -1);
    else b = '0';
  }

  else if (key === 'Escape') {
    clear();
  }
  else if (key === '^') {
    handlesequre('^');
  }
}

onMount(() => {
  window.addEventListener('keydown', handleKey);
});

onDestroy(() => {
  window.removeEventListener('keydown', handleKey);
});



  function happen(n) {
    if (b === '0') {
      b = n;
    } else {
      b += n;
    }
  }

function resulty() {
  if (b === '0') {
    resultValue = '0';
    return;
  }
  resultValue = eval(
    b.replace('×', '*')
     .replace('÷', '/')
     .replace(/\^/g, '**') 
  );
  b = resultValue;
}

  function clear() {
    b = '0';
    resultValue = '';
  }


function handlesequre(n) {
  if (b === '0') return;

  if (n === '√') {
    resultValue = sqrt(eval(b));
  } 
  else if (n === 'x²') {
    resultValue = pow(eval(b), 2);
  } 
  else if (n === '1/x') {
    resultValue = divide(1, eval(b));
  } 
  else if (n === '^') {
    b += '^';
    return;
  }

  b = resultValue.toString();
}

  function removenotall() {
    if (b.length === 1) {
      b = '0';
    } else {
      b = b.slice(0, -1);
    }
  }

</script>

<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">


<main>
  <div class="mx-auto overflow-hidden mt-10 shadow-lg mb-2  shadow-lg border rounded-lg md:w-3/6 sm:w-4/6" id="div1" >
    <div>
      <div class="p-5 text-white text-center text-3xl "><span id="calc">Calcu</span>lator</div>
       
      <div class="pt-16 p-5 pb-0 text-white text-right text-3xl" id="div2">{b}</div>
      <div class="p-5 text-white text-right text-3xl" id="div3">= <span class="text-orange-500">{resultValue}</span></div>

      
      <div class="flex items-stretch bg-gray-800 h-24">
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div id="div5" class="rounded-full h-20 w-20 flex items-center  justify-center shadow-lg border-2   focus:outline-none" on:click={() => removenotall('C')}>C</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen('*(')}>(</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen(')')}>)</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen('÷')}>÷</div>
        </div>
      </div>

      
      <div class="flex items-stretch bg-gray-800 h-24">
        {#each ['√', 'x²', '1/x', '^'] as n}
          <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
            <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => handlesequre(n)}>{n}</div>
           <!-- <div class="rounded-full h-20 w-20 flex items-center bg-purple-800 justify-center shadow-lg border-2 border-purple-700 hover:border-gray-500 focus:outline-none" on:click={() => newhandele('^')}>^</div> -->
          </div>
        {/each}
      </div>

    
      <div class="flex items-stretch bg-gray-800 h-24">
        {#each ['7','8','9','×'] as n}
          <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
            <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen(n)}>{n}</div>
          </div>
        {/each}
      </div>

      
      <div class="flex items-stretch bg-gray-800 h-24">
        {#each ['4','5','6','-'] as n}
          <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
            <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen(n)}>{n}</div>
          </div>
        {/each}
      </div>

      
      <div class="flex items-stretch bg-gray-800 h-24">
        {#each ['1','2','3','+'] as n}
          <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
            <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen(n)}>{n}</div>
          </div>
        {/each}
      </div>

  
      <div class="flex items-stretch bg-gray-800 h-24 mb-4">
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div id="div5" class="rounded-full h-20 w-20 flex items-center  justify-center shadow-lg border-2  focus:outline-none" on:click={() => clear()}>AC</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen('0')}>0</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div class="rounded-full h-20 w-20 flex items-center bg-gray-600 justify-center shadow-lg border-2 border-gray-600 hover:border-gray-500 focus:outline-none" on:click={() => happen('.')}>.</div>
        </div>
        <div class="flex-1 px-2 py-2 justify-center flex items-center text-white text-2xl font-semibold">
          <div id="div5" class="rounded-full h-20 w-20 flex items-center justify-center shadow-lg border-2 hover:border-3  hover:text-white-500 focus:outline-none" on:click={resulty}>=</div>
        </div>
      </div>

    </div>
  </div>
</main>


<style>
  #div1{
    background-color: var( --shadow-color);
    
  }

  #calc{
    color: var(--primary);
  }

#div2, #div3 {
    background-color: var( --foreground);
}

#div5:hover{
  --chart-3: oklch(0.5693 0 0);
    background-color: var( --chart-3);
    border-color: var( --chart-3);

}
#div5{
    background-color: var(--chart-1);
    border-color: var( --chart-1);
}
</style>