<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Garçom - Lanche Bem</title>
  <style>
    body { background-color: orange; font-family: Arial; max-width: 600px; margin: auto; padding: 20px; }
    h1 { text-align: center; color: darkred; }
    button, select { margin: 5px; padding: 10px; border-radius: 8px; border: none; font-size: 16px; cursor: pointer; }
    button { background-color: #1d3557; color: white; }
    button:hover { background-color: #457b9d; }
    li { background: white; margin: 5px 0; padding: 10px; border-radius: 8px; list-style: none;}
    .total { font-weight: bold; margin-top: 10px; }

/* caixa de mensagem animada*/
.mensagem {
    display: none;
position: fixed;
bottom: 20px;
right: 20px;
background-color: ghostwhite;
color: black;
padding: 15px 20px;
border-radius: 12px;
box-shadow: 0 5px 15px rgb(0, 0, 0.3);
max-width: 300px;
border-left: 8px solid;
z-index: 1000;
animation: slideIn 0.5s ease forwards;
font-family: arial;
}
#mensagem.success { border-color: green; }
#mensagem.error { border-color: red; }
#mensagem.warnig { border-color: orangered; }
#mensagem button{
    background-color: transparent;
    border: none;
    float: right;
    font-size: 16px;
    cursor: pointer;
    color: #999;
}
#mensagem button:hover {
    color: black;
}
@keyframes slideIn {
    from {transform:translateX(120%); opacity: 0; }
    to { transform: translateX(0); opacity: 1; }
}

  </style>
</head>
<body>

  <h1>Garçom - Lanche Bem</h1>

  <h2>Selecione a mesa</h2>
  <select id="mesa" onchange="carregarPedido()">
    <option value="">Selecione a mesa</option>
    <option value="1">Mesa 1</option>
    <option value="2">Mesa 2</option>
    <option value="3">Mesa 3</option>
    <option value="4">Mesa 4</option>
    <option value="5">Mesa 5</option>
  </select>

  <h2>Cardápio</h2>
  <div>
    <button onclick="adicionarItem('X-Burguer', 15)">🍔 X-Burguer (R$15)</button>
    <button onclick="adicionarItem('Pizza', 30)">🍕 Pizza (R$30)</button>
    <button onclick="adicionarItem('Refrigerante', 8)">🥤 Refrigerante (R$8)</button>
    <button onclick="adicionarItem('Batata Frita', 10)">🍟 Batata Frita (R$10)</button>
  </div>

  <h2>Pedido</h2>
  <ul id="listaPedido"></ul>
  <div class="total" id="total">Total: R$ 0</div>

  <button onclick="enviarPedido()">🚀 Enviar Pedido para Cozinha</button>

  <div id="mensagem" class="mensagem">
    <button onclick="fecharMensagem()">❌</button>
    <div id="conteudoMensagem"></div>
  </div>

  <script>
    let pedido = [];

    function getMesa() {
      return document.getElementById('mesa').value;
    }

    function adicionarItem(item, preco) {
      const mesa = getMesa();
      if (!mesa) {
        alert('⚠️ Selecione uma mesa antes de adicionar itens!');
        return;
      }
      pedido.push({ nome: item, preco: preco });
      atualizarLista();
      salvarPedido();
    }

    function removerItem(index) {
      pedido.splice(index, 1);
      atualizarLista();
      salvarPedido();
    }

    function atualizarLista() {
      const ul = document.getElementById('listaPedido');
      ul.innerHTML = '';
      let total = 0;

      pedido.forEach((item, index) => {
        const li = document.createElement('li');
        li.innerHTML = `${item.nome} - R$${item.preco} <button onclick="removerItem(${index})">❌</button>`;
        ul.appendChild(li);
        total += item.preco;
      });

      document.getElementById('total').innerText = `Total: R$ ${total}`;
    }

    function salvarPedido() {
      const mesa = getMesa();
      if (mesa) {
        localStorage.setItem(`pedido_mesa_${mesa}`, JSON.stringify(pedido));
      }
    }

    function carregarPedido() {
      const mesa = getMesa();
      if (mesa) {
        const dados = localStorage.getItem(`pedido_mesa_${mesa}`);
        pedido = dados ? JSON.parse(dados) : [];
        atualizarLista();
      } else {
        pedido = [];
        atualizarLista();
      }
    }

    function enviarPedido() {
      const mesa = getMesa();
      if (!mesa) {
        alert('⚠️ Selecione uma mesa antes de enviar o pedido!');
        return;
      }
      if (pedido.length === 0) {
        alert('⚠️ Adicione itens ao pedido antes de enviar!');
        return;
      }

      const pedidosCozinha = JSON.parse(localStorage.getItem('pedidos_cozinha')) || [];
      pedidosCozinha.push({ mesa: mesa, itens: pedido });
      localStorage.setItem('pedidos_cozinha', JSON.stringify(pedidosCozinha));

      const itensTexto = pedido.map(item => `- ${item.nome} (R$${item.preco})`).join('\n');
      const total = pedido.reduce((soma, item) => soma + item.preco, 0);
      
      mostrarMensagem(
        `✅ Pedido enviado para a cozinha!\nMesa: ${mesa}\nItens:\n${itensTexto}\nTotal: R$ ${total}`,
         'succes'
        );

localStorage.removeItem(`pedido_mesa_${mesa}`);
pedido = [];
atualizarLista();
    }

    function mostrarMensagem(texto, tipo = 'success') {
        const msgDiv = document.getElementById('mensagem');
        const conteudo = document.getElementById('conteudoMensagem');

        conteudo.innerText =  texto;

        msgDiv.className = 'mensagem' + tipo;
        msgDiv.style.display = 'block';

        clearTimeout(msgDiv.esconder);

        msgDiv.esconder = setTimeout (() => {
            msgDiv.style.display = 'none';
        }, 6000);
    }

    function fecharMensagem(){
        const msgDiv = document.getElementById('mensagem');
        msgDiv.style.display = 'none';
    }

    window.onload = () => {
      const mesaSelecionada = getMesa();
      if (mesaSelecionada) {
        carregarPedido();
      }
    };
  </script>
</body>
</html>
