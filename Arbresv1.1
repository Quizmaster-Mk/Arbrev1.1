<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Arbre de Décision Comics - Votes Collectifs</title>
<style>
  body {
    background: #121212;
    color: #fff;
    font-family: 'Arial', sans-serif;
    display: flex;
    justify-content: center;
    padding: 50px;
  }
  .tree {
    background: #1a1a1a;
    padding: 20px;
    border-radius: 10px;
    width: 400px;
  }
  h2 {
    text-align: center;
    color: #e62429;
  }
  #choices button {
    margin: 5px 0;
    padding: 10px;
    width: 100%;
    border: none;
    border-radius: 5px;
    background: #e62429;
    color: white;
    cursor: pointer;
    font-size: 14px;
  }
  #choices button:hover {
    background: #ff3b42;
  }
  #voteStatus {
    margin-top: 10px;
    text-align: center;
    font-size: 14px;
    color: #ccc;
  }
</style>
</head>
<body>

<div class="tree">
  <h2>Marvel : Thanos a gagné</h2>
  <p id="marvelText">Et si Thanos avait gagné sur Terre ?</p>
  <div id="choices"></div>
  <div id="voteStatus">Votes : 0</div>
</div>

<script>
const marvelTree = {
  0: { 
    text: "Et si Thanos avait gagné sur Terre ?", 
    choices: [
      { text: "Les héros se regroupent", next: 1 },
      { text: "L’univers s’effondre", next: 2 }
    ]
  },
  1: { 
    text: "Iron Man et Captain America forment un plan.", 
    choices: [
      { text: "Appeler Doctor Strange", next: 3 },
      { text: "Chercher de nouvelles alliances", next: 4 }
    ]
  },
  2: { 
    text: "La réalité est en chaos.", 
    choices: [
      { text: "Créer un refuge secret", next: 5 },
      { text: "Tenter de réparer le temps", next: 6 }
    ]
  },
  3: { text: "Doctor Strange ouvre un portail vers une autre dimension.", choices: [] },
  4: { text: "Les héros trouvent de nouveaux alliés intergalactiques.", choices: [] },
  5: { text: "Le refuge protège quelques survivants.", choices: [] },
  6: { text: "Le temps est réparé mais à un coût terrible.", choices: [] }
};

let currentNode = 0;
let votes = [];
let voteTimeout = null;

function renderTree(nodeId) {
  const node = marvelTree[nodeId];
  currentNode = nodeId;
  votes = [];
  clearTimeout(voteTimeout);

  document.getElementById("marvelText").innerText = node.text;
  const choicesDiv = document.getElementById("choices");
  const voteStatus = document.getElementById("voteStatus");
  choicesDiv.innerHTML = "";
  voteStatus.innerText = "Votes : 0";

  if(node.choices.length === 0) return;

  node.choices.forEach((choice, index) => {
    const btn = document.createElement("button");
    btn.innerText = choice.text;
    btn.onclick = () => {
      votes.push(index);
      voteStatus.innerText = `Votes : ${votes.length}`;
    };
    choicesDiv.appendChild(btn);
  });

  // Après 30 secondes, on sélectionne le choix le plus voté
  voteTimeout = setTimeout(() => {
    if(votes.length === 0) {
      alert("Personne n'a voté, choix aléatoire !");
      const randomIndex = Math.floor(Math.random() * node.choices.length);
      renderTree(node.choices[randomIndex].next);
      return;
    }
    // Comptage des votes
    const counts = {};
    votes.forEach(v => counts[v] = (counts[v] || 0) + 1);
    const maxVotes = Math.max(...Object.values(counts));
    const winners = Object.keys(counts).filter(k => counts[k] === maxVotes);
    const winnerIndex = parseInt(winners[Math.floor(Math.random() * winners.length)]);
    renderTree(node.choices[winnerIndex].next);
  }, 30000); // 30 secondes pour voter
}

// Initialisation
renderTree(0);
</script>

</body>
</html>
