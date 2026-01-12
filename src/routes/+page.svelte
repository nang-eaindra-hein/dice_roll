<script lang="ts">
  let showResults = $state(false);
  let isRolling = $state(false);
  let currentDiceValue = $state<number | null>(null);
  let currentPlayerIndex = $state<number | null>(null);
  let users = $state<{ name: string; value: number | null }[]>([]);
  let nameValue = $state("");
  let rotationX = $state(45);
  let rotationY = $state(45);

  function putNewName() {
    const trimmed = nameValue.trim();
    if (!trimmed) return;
    nameValue = "";
    users.push({
      name: trimmed,
      value: null,
    });
  }
  function delay(ms: number) {
    return new Promise((resolve) => setTimeout(resolve, ms));
  }

  function setDiceRotation(value: number) {
    switch (value) {
      case 1:
        rotationX = 45;
        rotationY = 45;
        break;
      case 2:
        rotationX = 45;
        rotationY = -45;
        break;
      case 3:
        rotationX = -45;
        rotationY = 45;
        break;
      case 4:
        rotationX = -45;
        rotationY = -45;
        break;
      case 5:
        rotationX = 0;
        rotationY = 0;
        break;
      case 6:
        rotationX = 90;
        rotationY = 0;
        break;
    }
  }
  //roll 6 face
  async function rollDice() {
    if (users.length === 0 || isRolling) return;

    showResults = true;
    isRolling = true;
    users.forEach((p) => (p.value = null));
    currentDiceValue = null;
    for (let i = 0; i < users.length; i++) {
      await delay(500);
      currentPlayerIndex = i;
      const roll = Math.floor(Math.random() * 6) + 1;
      users[i].value = roll;
      currentDiceValue = roll;
      setDiceRotation(roll);
    }

    isRolling = false;

    currentPlayerIndex = null;
  }
</script>

<div class="flex items-center justify-center h-screen bg-amber-100">
  <!--roll dice-->

  <div class="text-center space-y-5">
    <div
      class="text-center bg-red-950 italic rounded w-full py-1 text-white border font-bold"
    >
      Roll the dice!
    </div>
    <div class="flex space-x-4">
      <div>enter players' name:</div>
      <input
        type="text"
        bind:value={nameValue}
        placeholder="name"
        class="border"
      />
      <button
        onclick={putNewName}
        class="shadow-lg bg-white px-2 cursor-pointer">put</button
      >
    </div>
    <div class="underline font-semibold">players list</div>
    {#each users as u, i}
      <div>{i + 1}. {u.name}</div>
    {/each}
    <!--dice
    <div
      class="flex justify-center items-center transform-3d relative w-[100px] h-[100px] transition-transform duration-500"
      style={`transform: rotateX(${rotationX}deg) rotateY(${rotationY}deg);`}
    >
      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform translate-z-[50px] after:w-[30px] after:h-[30px] after:bg-[#f63330] after:-m-15px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>

      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform rotate-x-180 translate-z-[50px] after:-m-30px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>

      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform translate-z-[50px] rotate-x-90 after:-m-30px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>

      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform translate-z-[50px] -rotate-x-90 after:-m-36px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>

      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform translate-z-[50px] rotate-y-90 after:-m-35px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>

      <div
        class="absolute border-5 border-r-2xl bg-linear-150 w-[100%] h-[100%] border-[#f6f3f0] before:-translate-z-1 before:content-'' after:top-[50%]
    after:bottom-[50%] after:w-[15px] after:h-[15px] after:bg-[#131210] after:border-r-[50%] transform translate-z-[50px] -rotate-y-90 after:-m-30px"
        style="background:linear-gradient(145deg,#dddbd8,#ffff)"
      ></div>
    </div>-->
    <!--btn-->
    <button
      class="cursor-pointer shadow-2xl bg-white rounded-xl px-4 py-2 disabled:opacity-50"
      onclick={rollDice}
      disabled={isRolling}
    >
      {#if isRolling}
        rolling...
      {:else}
        🎲🙈 Roll Dice
      {/if}
    </button>
    <!--result-->
    {#if showResults}
      {#each users as u, i}
        {#if u.value !== null}
          <div
            class={`flex justify-between bg-white px-3 py-1 rounded-lg ${
              i === currentPlayerIndex ? "ring-2 ring-red-400" : ""
            }`}
          >
            <div class="text-blue-950 font-bold">Roll {u.name}:</div>
            <div class="text-blue-950 font-bold">
              {u.value === null ? " " : u.value}
            </div>
          </div>
        {/if}
      {/each}
      <button
        onclick={() => {
          ((showResults = false), (nameValue = ""), (users = []));
        }}
        class="shadow-xl rounded-xl px-2 bg-white">reset</button
      >
    {/if}
  </div>
</div>
