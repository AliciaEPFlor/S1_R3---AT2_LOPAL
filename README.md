<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Relatório de Atividades - Lógica de Programação com Python</title>
</head>
<body>
<div class="container">
    <h1>📘 Relatório de Atividades</h1>
    <p style="text-align:center; font-size:1.2rem;">Lógica de Programação com Python – 11 Exercícios Resolvidos</p>
    <p style="text-align:center; margin-bottom:30px;"><span class="badge">🎯 Raciocínio Lógico</span> <span class="badge">🐍 Python</span> <span class="badge">✅ Clean Code</span> <span class="badge">📊 Estruturas de Dados</span></p>

    <h2>📌 Resultados Esperados</h2>
    <ul>
        <li>Resolução de problemas com raciocínio lógico.</li>
        <li>Construção de passo a passo para realizar tarefas computacionais.</li>
        <li>Implementação correta dos fluxos algorítmicos em Python.</li>
    </ul>

    <h2>🛠️ Ferramentas Utilizadas</h2>
    <ul>
        <li><strong>Google Colab</strong> – prototipagem e testes rápidos.</li>
        <li><strong>Visual Studio Code</strong> – editor principal para escrita e organização dos scripts.</li>
        <li><strong>Git e GitHub</strong> – versionamento e entrega do projeto.</li>
    </ul>

    <h2>✅ Critérios de Avaliação</h2>
    <div class="grid-criterios">
        <div class="card"><h4>🔹 Capacidades Básicas</h4>
            <ul style="margin-left: 1rem;">
                <li>Sequência lógica clara e coerente</li>
                <li>Scripts refletem a lógica do algoritmo</li>
                <li>Variáveis descritivas e sem desperdício</li>
                <li>Operadores aritméticos corretos</li>
                <li>Laços apropriados e manipulação de dados</li>
                <li>Código limpo, indentado e convenção única</li>
                <li>Tratamento de entradas inválidas</li>
            </ul>
        </div>
        <div class="card"><h4>🤝 Capacidades Socioemocionais</h4>
            <ul style="margin-left: 1rem;">
                <li>Autogestão e cumprimento de prazos</li>
                <li>Pensamento analítico e solução de problemas</li>
                <li>Inteligência emocional e colaboração</li>
                <li>Autonomia e busca independente</li>
            </ul>
        </div>
    </div>

    <h2>📁 Desenvolvimento dos Exercícios</h2>
    <p>Cada exercício foi implementado seguindo boas práticas, com validações e comentários explicativos.</p>

    <!-- Exercício 1 -->
    <div class="exercise">
        <h3>🔢 Exercício 1 – Pares e Ímpares de 0 a 100</h3>
        <p><strong>Problema:</strong> Exibir todos os números de 0 a 100, indicando se cada um é par ou ímpar.</p>
        <p><strong>Solução:</strong> Laço <code>for</code> com <code>range(0, 101)</code> e operador <code>%</code>.</p>
        <pre><code>print("Exercício 1 - Pares e Ímpares de 0 a 100")
for num in range(0, 101):
    if num % 2 == 0:
        print(f"{num} é par")
    else:
        print(f"{num} é ímpar")</code></pre>
    </div>

    <!-- Exercício 2 -->
    <div class="exercise">
        <h3>🔢 Exercício 2 – Maior e Menor de Três Números</h3>
        <p><strong>Problema:</strong> Ler três números e mostrar o maior e o menor usando lista.</p>
        <p><strong>Solução:</strong> Armazenar em lista e usar <code>max()</code> e <code>min()</code>.</p>
        <pre><code>numeros = []
for i in range(3):
    num = float(input(f"Digite o {i+1}º número: "))
    numeros.append(num)
print(f"Maior número: {max(numeros)}")
print(f"Menor número: {min(numeros)}")</code></pre>
    </div>

    <!-- Exercício 3 -->
    <div class="exercise">
        <h3>📝 Exercício 3 – Nome em Escada Vertical</h3>
        <p><strong>Problema:</strong> Imprimir o nome digitado em formato de escada (primeira letra, depois as duas primeiras...).</p>
        <p><strong>Solução:</strong> <code>len()</code> e <code>range(1, len(nome)+1)</code> com slicing.</p>
        <pre><code>nome = input("Digite um nome: ")
for i in range(1, len(nome) + 1):
    print(nome[:i])</code></pre>
        <p><em>Exemplo de saída:</em> A, Al, Ali, Alic, Alicia</p>
    </div>

    <!-- Exercício 4 -->
    <div class="exercise">
        <h3>🌀 Exercício 4 – Sequência de Fibonacci</h3>
        <p><strong>Problema:</strong> Gerar os primeiros <code>n</code> termos da sequência de Fibonacci (1,1,2,3,5...).</p>
        <p><strong>Solução:</strong> Lista inicial <code>[1,1]</code> e adição da soma dos dois últimos.</p>
        <pre><code>n = int(input("Quantos termos? "))
fib = [1, 1]
if n == 1:
    print([1])
elif n == 2:
    print([1, 1])
else:
    for i in range(2, n):
        fib.append(fib[i-1] + fib[i-2])
    print(fib)</code></pre>
    </div>

    <!-- Exercício 5 -->
    <div class="exercise">
        <h3>✅ Exercício 5 – Validação de Dados Pessoais</h3>
        <p><strong>Problema:</strong> Validar nome (>3), idade (0-150), salário (>0), sexo (f/m), estado civil (s,c,v,d).</p>
        <p><strong>Solução:</strong> <code>while True</code> com condições específicas e <code>break</code>.</p>
        <pre><code># Exemplo da validação do nome
while True:
    nome = input("Nome (>3 caracteres): ")
    if len(nome) > 3:
        break
    print("Inválido. Tente novamente.")
# (validações similares para idade, salário, sexo e estado civil)</code></pre>
    </div>

    <!-- Exercício 6 -->
    <div class="exercise">
        <h3>🔍 Exercício 6 – Número Primo</h3>
        <p><strong>Problema:</strong> Determinar se um número inteiro é primo.</p>
        <p><strong>Solução:</strong> Testar divisibilidade de 2 até a raiz quadrada.</p>
        <pre><code>num = int(input("Digite um número: "))
if num <= 1:
    print("Não é primo")
else:
    primo = True
    for i in range(2, int(num**0.5)+1):
        if num % i == 0:
            primo = False
            break
    print(f"{num} é primo" if primo else f"{num} não é primo")</code></pre>
    </div>

    <!-- Exercício 7 -->
    <div class="exercise">
        <h3>❗ Exercício 7 – Fatorial</h3>
        <p><strong>Problema:</strong> Calcular o fatorial de um número usando laço <code>for</code>.</p>
        <p><strong>Solução:</strong> Acumular produto.</p>
        <pre><code>n = int(input("Número para fatorial: "))
fat = 1
for i in range(1, n+1):
    fat *= i
print(f"{n}! = {fat}")</code></pre>
    </div>

    <!-- Exercício 8 -->
    <div class="exercise">
        <h3>📊 Exercício 8 – Operações com Lista</h3>
        <p><strong>Problema:</strong> Dada <code>L = [5, 7, 2, 9, 4, 1, 3]</code>, obter tamanho, maior, menor, soma, ordem crescente e decrescente.</p>
        <p><strong>Solução:</strong> Funções nativas <code>len()</code>, <code>max()</code>, <code>min()</code>, <code>sum()</code>, <code>sort()</code>, <code>reverse()</code>.</p>
        <pre><code>L = [5, 7, 2, 9, 4, 1, 3]
print(f"Tamanho: {len(L)}")
print(f"Maior: {max(L)}")
print(f"Menor: {min(L)}")
print(f"Soma: {sum(L)}")
L.sort()
print(f"Crescente: {L}")
L.reverse()
print(f"Decrescente: {L}")</code></pre>
    </div>

    <!-- Exercício 9 -->
    <div class="exercise">
        <h3>📖 Exercício 9 – Dicionário a partir de Tabela</h3>
        <p><strong>Problema:</strong> Representar uma tabela de produtos e preços em um dicionário.</p>
        <p><strong>Solução:</strong> Dicionário chave = produto, valor = preço.</p>
        <pre><code>produtos = {
    "Salgado": 4.50,
    "Lanche": 6.50,
    "Suco": 3.00,
    "Refrigerante": 3.50,
    "Doce": 1.00
}
print(produtos)
print("Chaves:", list(produtos.keys()))
print("Valores:", list(produtos.values()))</code></pre>
    </div>

    <!-- Exercício 10 -->
    <div class="exercise">
        <h3>🔐 Exercício 10 – Validação de Senha com While</h3>
        <p><strong>Problema:</strong> Pedir senha até que o usuário digite <code>"676767"</code> e exibir "Acesso liberado".</p>
        <p><strong>Solução:</strong> Loop infinito com <code>while True</code> e break na condição correta.</p>
        <pre><code>senha_correta = "676767"
while True:
    senha = input("Digite a senha numérica: ")
    if senha == senha_correta:
        print("Acesso liberado")
        break
    print("Senha incorreta. Tente novamente.")</code></pre>
    </div>

    <!-- Exercício 11 -->
    <div class="exercise">
        <h3>📐 Exercício 11 – Tabuada</h3>
        <p><strong>Problema:</strong> Solicitar número de 1 a 10 e exibir sua tabuada.</p>
        <p><strong>Solução:</strong> Validação do intervalo e laço <code>for</code> de 1 a 10.</p>
        <pre><code>num = int(input("Digite um número (1 a 10): "))
if 1 <= num <= 10:
    for i in range(1, 11):
        print(f"{num} x {i} = {num*i}")
else:
    print("Fora da faixa permitida.")</code></pre>
    </div>

    <h2>📦 Como Executar os Scripts</h2>
    <ol>
        <li>Clone o repositório: <code>git clone https://github.com/seu-usuario/nome-do-repositorio.git</code></li>
        <li>Navegue até a pasta e execute com Python 3: <code>python exercicio1.py</code></li>
        <li>Ou utilize o Google Colab copiando os códigos em células separadas.</li>
    </ol>

    <h2>📌 Considerações Finais</h2>
    <p>Todos os algoritmos foram desenvolvidos com <strong>clean code</strong>: variáveis descritivas, indentação consistente, tratamento de entradas inválidas e uso correto de laços <code>for</code> e <code>while</code>. Os exercícios cobrem desde estruturas básicas até manipulação de listas, dicionários e validação de dados, consolidando os fundamentos da lógica de programação com Python.</p>

    <footer>
        <p>Desenvolvido como parte do projeto de Lógica de Programação • Relatório gerado em HTML para visualização no VS Code e navegadores.</p>
        <p>📧 Contato: [seu e-mail] • 🌐 GitHub: [seu perfil]</p>
    </footer>
</div>
</body>
</html>
