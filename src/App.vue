<script setup lang="ts">
import Card from "./components/Card.vue";
import ImageCard from "./components/ImageCard.vue";
import Navbar from "./components/Navbar.vue";
interface decklist {
  author: string;
  main: Array<string>;
  extra: Array<string>;
  side: Array<string>;
}
let decklist: decklist;
let deckInput: JSON = JSON.parse("{}");

function readDeck(event: any) {
  const file = event.target.files[0];
  const reader = new FileReader();

  reader.onload = function () {
    let content = reader.result;
    // console.log(content);
    decklist = createDecklist(content.toString());
    // console.log(decklist);
    console.log(deckInput);
    /*
    decklistMain.innerHTML = "";
    decklistExtra.innerHTML = "";
    decklistSide.innerHTML = "";
    if (decklist.main) {
      decklist.main.forEach((card) => {
        decklistMain.innerHTML += `<img src="https://pikashi974.github.io/Tierlist/src/img/${card}.jpg"
          style="width: 100%;">`;
      });
    }

    if (decklist.extra) {
      decklist.extra.forEach((card) => {
        decklistExtra.innerHTML += `<img src="https://pikashi974.github.io/Tierlist/src/img/${card}.jpg"
           style="width: 100%;">`;
      });
    }

    if (decklist.side) {
      decklist.side.forEach((card) => {
        decklistSide.innerHTML += `<img src="https://pikashi974.github.io/Tierlist/src/img/${card}.jpg"
           style="width: 100%;">`;
      });
    }
    */
    //
    //https://pikashi974.github.io/Tierlist//src/img/10000.jpg
  };

  reader.onerror = function () {
    console.error("Error reading the file");
  };

  reader.readAsText(file, "utf-8");
}
function createDecklist(deckString: string): decklist {
  let json: decklist = {
    author: "",
    main: [],
    extra: [],
    side: [],
  };
  let data = deckString.split(/(#main|#extra|!side)/gm);
  let key = "";
  data.forEach((element: string) => {
    if (element.match(/(#created by)/gm)) {
      key = "author";
      console.log(element.replace(/(#created by)/gm, "").replace("\r\n", ""));

      json.author = element.replace(/(#created by)/gm, "").replace("\r\n", "");
    } else if (element.match(/(#main|#extra|!side)/gm)) {
      key = element?.replace("#", "").replace("!", "");
      switch (key) {
        case "main":
          json.main = [];
          break;
        case "extra":
          json.extra = [];
          break;
        case "side":
          json.side = [];
          break;
        default:
          break;
      }
    } else {
      json[key] = element.split("\r\n").filter((obj) => obj != "");
    }
  });
  deckInput = showDecklist(json);
  return json;
}
function showDecklist(decklistInput: decklist): JSON {
  let jsonOutput: JSON;
  jsonOutput = JSON.parse("{}");
  decklistInput.main.forEach((value) => {
    if (Object.keys(jsonOutput).includes(value)) {
      jsonOutput[value] = jsonOutput[value] + 1;
    } else {
      jsonOutput[value] = 1;
    }
  });
  decklistInput.extra.forEach((value) => {
    if (Object.keys(jsonOutput).includes(value)) {
      jsonOutput[value] = jsonOutput[value] + 1;
    } else {
      jsonOutput[value] = 1;
    }
  });
  decklistInput.side.forEach((value) => {
    if (Object.keys(jsonOutput).includes(value)) {
      jsonOutput[value] = jsonOutput[value] + 1;
    } else {
      jsonOutput[value] = 1;
    }
  });
  return jsonOutput;
}
</script>

<template>
  <Navbar />
  <!-- <header></header>-->

  <main>
    <div class="m-5">
      <label for="formFile" class="form-label mt-4">Choose your decklist</label>
      <input
        class="form-control"
        type="file"
        id="formFile"
        @change="(event: any) => readDeck(event)"
      />
    </div>
    <div id="decklist">
      <div v-for="card in Object.keys(deckInput)" :key="card">
        <ImageCard title="{{card}}" />
      </div>
    </div>
    <div class="d-grid" style="grid-template-columns: 25% 25% 25% 25%">
      <Card title="Starter" />
      <Card title="Tuto" />
      <Card title="Extenders" />
      <Card title="Garnet" />
      <Card title="Handtrap" />
      <Card title="Boardbreakers" />
      <Card title="Locks" />
      <Card title="Endboard" />
    </div>
  </main>
</template>
