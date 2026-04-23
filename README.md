README - Exercícios de Manipulação do DOM com JavaScript
📋 Visão Geral
Este repositório contém três exercícios demonstrando diferentes formas de manipular a lista de itens no DOM usando JavaScript. Os exemplos abordam desde a adição simples de itens até o uso avançado de DocumentFragment para otimização de performance.

📁 Estrutura dos Arquivos
text
📂 Exercicios-DOM/
├── index.html      # Adição simples de itens
├── index2.html     # Criação de lista com DocumentFragment
└── index3.html     # Lista de times com array e fragmento
🚀 Exercício 1 - index.html
Descrição
Adiciona itens individualmente a uma lista não ordenada através de um botão.

Funcionalidades
✅ Botão "Adicionar item" cria um novo elemento <li>

✅ Cada novo item recebe o texto padrão "Novo item"

✅ Os itens são adicionados ao final da lista

Código Principal
javascript
function adicionarItem() {
     const lista = document.getElementById('lista');
     const novoItem = document.createElement('li');
     novoItem.textContent = "Novo item";
     lista.appendChild(novoItem);
}
Como Testar
Abra o arquivo index.html no navegador

Clique repetidamente no botão "Adicionar item"

Observe os novos itens surgindo na lista

🚀 Exercício 2 - index2.html
Descrição
Cria uma lista com 5 itens de uma só vez utilizando DocumentFragment para melhor performance.

Funcionalidades
✅ Botão "Criar Lista" gera 5 itens (Item 1 ao Item 5)

✅ Utiliza DocumentFragment para evitar reflows múltiplos

✅ Botão é desabilitado após a criação da lista

✅ Texto do botão muda para "Lista Criada!"

Código Principal
javascript
document.getElementById('criarListaBtn').addEventListener('click', function() {
    const fragment = document.createDocumentFragment();
    for(let i = 1; i <= 5; i++) {
        const li = document.createElement('li');
        li.textContent = `Item ${i}`;
        fragment.appendChild(li);
    }
    const lista = document.getElementById('minhaLista');
    lista.appendChild(fragment);
    this.disabled = true;
    this.textContent = 'Lista Criada!';
});
Como Testar
Abra o arquivo index2.html no navegador

Clique no botão "Criar Lista"

Observe os 5 itens aparecendo simultaneamente

Note que o botão fica desabilitado após o uso

Vantagem do DocumentFragment
Todos os elementos são adicionados à memória primeiro

Apenas uma operação de renderização é executada

Performance superior para grandes volumes de dados

🚀 Exercício 3 - index3.html
Descrição
Cria uma lista de times de futebol a partir de um array pré-definido.

Funcionalidades
✅ Array com 9 times brasileiros pré-cadastrados

✅ Botão "Adicionar time" cria a lista completa

✅ Utiliza forEach para iterar sobre o array

✅ Implementa DocumentFragment para melhor performance

Código Principal
javascript
const nomes = ["Santos", "Flamengo", "São Paulo", "Palmeiras", 
               "Corinthians", "Cruzeiro", "Inter", "Remo", "Bahia"];

function criarLista() {
    const fragmento = document.createDocumentFragment();

    nomes.forEach(function(nome) {
        const item = document.createElement("li");
        item.textContent = nome;
        fragmento.appendChild(item);
    });

    const lista = document.getElementById("lista");
    lista.appendChild(fragmento);
}
Times Incluídos
#	Time
1	Santos
2	Flamengo
3	São Paulo
4	Palmeiras
5	Corinthians
6	Cruzeiro
7	Inter
8	Remo
9	Bahia
Como Testar
Abra o arquivo index3.html no navegador

Clique no botão "Adicionar time"

Todos os 9 times aparecerão na lista de uma vez

📊 Comparativo dos Métodos
Característica	Exercício 1	Exercício 2	Exercício 3
Método de Inserção	appendChild individual	DocumentFragment	DocumentFragment + Array
Quantidade de Itens	Ilimitada (1 por clique)	Fixa (5 itens)	Fixa (9 itens)
Personalização	Texto fixo	Texto dinâmico com índice	Array pré-definido
Reflows na DOM	Múltiplos (um por item)	Único	Único
Botão reutilizável	✅ Sim	❌ Não (desabilita)	✅ Sim
Performance	Baixa (muitos itens)	Alta	Alta
Caso de uso ideal	Poucos itens sob demanda	Múltiplos itens estáticos	Dados vindos de fonte externa
🎯 Conceitos Abordados
1. Manipulação do DOM
document.getElementById() - Selecionar elementos

document.createElement() - Criar novos elementos

appendChild() - Adicionar elementos ao DOM

2. DocumentFragment
document.createDocumentFragment() - Criar fragmento

Reduz reflows/repaints

Melhora performance significativa

3. Eventos
onclick (inline HTML)

addEventListener() (separação de preocupações)

4. Arrays e Loops
forEach() - Iteração sobre arrays

for loop tradicional

Template strings (`Item ${i}`)

💡 Boas Práticas Demonstradas
✅ Performance - Uso de DocumentFragment para operações em lote
✅ Manutenibilidade - Código limpo e organizado
✅ Experiência do Usuário - Feedback visual (botão desabilitado)
✅ Separação - HTML, CSS e JavaScript (quando possível)

🔧 Como Executar os Exercícios
Pré-requisitos
Navegador web moderno (Chrome, Firefox, Edge, Safari)

Editor de código (opcional para visualização)

Passos
Clone ou baixe os arquivos para seu computador

Navegue até a pasta dos arquivos

Abra cada arquivo .html diretamente no navegador

Teste os botões e observe os resultados

Execução Alternativa
bash
# Se tiver Python instalado, pode usar um servidor local:
python -m http.server 8000

# Ou com Node.js (Live Server)
npx live-server
🧪 Teste de Performance
Para testar a diferença de performance entre os métodos:

javascript
// Teste no console do navegador (Exercício 1 vs Exercício 2)

// Método ineficiente (múltiplos appends)
console.time('Múltiplos appends');
for(let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    document.body.appendChild(li);
}
console.timeEnd('Múltiplos appends');

// Método eficiente (DocumentFragment)
console.time('DocumentFragment');
const fragment = document.createDocumentFragment();
for(let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    fragment.appendChild(li);
}
document.body.appendChild(fragment);
console.timeEnd('DocumentFragment');
📚 Aprendizados
Exercício 1
Adição básica de elementos ao DOM

Eventos inline HTML

Exercício 2
Vantagens do DocumentFragment

Desabilitar botões programaticamente

Alteração de texto de botões

Exercício 3
Integração de arrays com DOM

Iteração com forEach

Criação dinâmica de listas a partir de dados

🎨 Possíveis Melhorias
Para Exercício 1
javascript
// Adicionar input para texto personalizado
// Botão para remover último item
// Limitar quantidade máxima de itens
Para Exercício 2
javascript
// Permitir escolher quantidade de itens
// Adicionar animação ao criar lista
// Botão para recriar lista (reset)
Para Exercício 3
javascript
// Input para adicionar novos times ao array
// Ordenação alfabética da lista
// Remover times da lista
// Persistir dados no localStorage
📝 Licença
Este material é de uso educacional e pode ser livremente utilizado para aprendizado de JavaScript e manipulação do DOM.

🤝 Contribuição
Sinta-se à vontade para:

Reportar bugs

Sugerir melhorias

Compartilhar com outros estudantes

Desenvolvido para fins educacionais - Manipulação do DOM com JavaScript 🚀

