<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anotações - Exercícios de Lógica com Python</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7fc;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 16px;
            padding: 30px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }
        h1, h2 {
            color: #0f3b5c;
        }
        hr {
            margin: 20px 0;
            border: none;
            height: 2px;
            background: linear-gradient(90deg, #2c6e9e, #cbd5e1);
        }
        figure {
            margin: 20px 0;
            text-align: center;
            background: #f8fafc;
            padding: 15px;
            border-radius: 12px;
            border: 1px solid #e2e8f0;
        }
        img {
            max-width: 100%;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        figcaption i {
            color: #2c6e9e;
            font-size: 0.9rem;
        }
        pre {
            background: #1e2a3a;
            color: #e2e8f0;
            padding: 15px;
            border-radius: 12px;
            overflow-x: auto;
            font-family: 'Fira Code', monospace;
            margin: 15px 0;
        }
        code {
            font-family: monospace;
        }
        .badge {
            background: #e9ecef;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.8rem;
        }
    </style>
</head>
<body>
<div class="container">
    <div align="center">
        <h1>📘 Exercícios de Lógica de Programação - Python</h1>
        <p>11 algoritmos resolvidos usando estruturas de repetição, condicionais, listas, dicionários e validação de dados</p>
    </div>
    <hr>

   <div align="justify">
        <h2>📌 DESCRIÇÃO DO PROJETO</h2>
        <p>Conjunto de scripts em Python que resolvem problemas clássicos de programação:</p>
        <li>🔢 Pares e ímpares</li>
        <li>📊 Maior / menor valor em lista</li>
        <li>📐 Escada com nome</li>
        <li>🌀 Sequência de Fibonacci</li>
        <li>✅ Validação de dados (nome, idade, salário, sexo, estado civil)</li>
        <li>🔍 Números primos</li>
        <li>❗ Cálculo fatorial</li>
        <li>📈 Operações com listas</li>
        <li>📖 Dicionário a partir de tabela</li>
        <li>🔐 Validação de senha com while</li>
        <li>📋 Tabuada</li>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 1 ========== -->
<div align="justify">
        <h2>🔢 EXERCÍCIO 1 – Pares e Ímpares de 0 a 100</h2>
    
<figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Execução+Exercício+1" alt="Saída do terminal mostrando pares e ímpares">
                <br>
                <i>Exemplo da saída: 0 é par, 1 é ímpar, ... até 100</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 2 ========== -->
    <div align="justify">
        <h2>🔢 EXERCÍCIO 2 – Maior e Menor de Três Números</h2>
        <p>Uso de lista e funções <code>max()</code> e <code>min()</code>.</p>
        <pre><code>numeros = []
for i in range(3):
    numeros.append(float(input(f"Digite o {i+1}º número: ")))
print(f"Maior: {max(numeros)} | Menor: {min(numeros)}")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Execução+Exercício+2" alt="Interface de entrada e saída">
                <br>
                <i>Entrada: 10, 25, 7 → Maior: 25, Menor: 7</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 3 ========== -->
    <div align="justify">
        <h2>📝 EXERCÍCIO 3 – Nome em Escada Vertical</h2>
        <p>Slicing de strings dentro de um laço <code>for</code>.</p>
        <pre><code>nome = input("Digite um nome: ")
for i in range(1, len(nome)+1):
    print(nome[:i])</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Execução+Exercício+3" alt="Nome em escada">
                <br>
                <i>Entrada: "ALICE" → A / AL / ALI / ALIC / ALICE</i>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 4 ========== -->
    <div align="justify">
        <h2>🌀 EXERCÍCIO 4 – Sequência de Fibonacci</h2>
        <p>Geração do n-ésimo termo a partir da soma dos dois últimos.</p>
        <pre><code>n = int(input("Quantos termos? "))
fib = [1,1]
for i in range(2, n):
    fib.append(fib[i-1] + fib[i-2])
print(fib[:n])</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Fibonacci+Termos" alt="Sequência de Fibonacci">
                <br>
                <i>n=8 → [1, 1, 2, 3, 5, 8, 13, 21]</i>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 5 ========== -->
    <div align="justify">
        <h2>✅ EXERCÍCIO 5 – Validação de Dados</h2>
        <p>Valida com <code>while True</code> e <code>break</code>: nome (>3), idade (0-150), salário (>0), sexo (f/m), estado civil (s/c/v/d).</p>
        <pre><code>while True:
    nome = input("Nome (>3 caracteres): ")
    if len(nome) > 3: break
    print("Inválido!")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x250?text=Validação+contínua" alt="Loop de validação">
                <br>
                <i>O programa só avança quando todos os campos estiverem corretos.</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 6 ========== -->
    <div align="justify">
        <h2>🔍 EXERCÍCIO 6 – Número Primo</h2>
        <p>Verifica divisibilidade até a raiz quadrada do número.</p>
        <pre><code>num = int(input("Número: "))
primo = num > 1
for i in range(2, int(num**0.5)+1):
    if num % i == 0:
        primo = False
        break
print("Primo" if primo else "Não primo")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Número+Primo" alt="Resultado para 17 e 18">
                <br>
                <i>17 → primo / 18 → não primo</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 7 ========== -->
    <div align="justify">
        <h2>❗ EXERCÍCIO 7 – Fatorial com FOR</h2>
        <p>Acumulador multiplicativo.</p>
        <pre><code>n = int(input("Número: "))
fat = 1
for i in range(1, n+1):
    fat *= i
print(f"{n}! = {fat}")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Fatorial" alt="Cálculo fatorial">
                <br>
                <i>5! = 120</i>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 8 ========== -->
    <div align="justify">
        <h2>📊 EXERCÍCIO 8 – Operações com Lista</h2>
        <p>Lista L = [5, 7, 2, 9, 4, 1, 3]. Funções <code>len(), max(), min(), sum(), sort(), reverse()</code>.</p>
        <pre><code>L = [5,7,2,9,4,1,3]
print(f"Tamanho: {len(L)} | Maior: {max(L)} | Menor: {min(L)}")
print(f"Soma: {sum(L)}")
L.sort(); print(f"Crescente: {L}")
L.reverse(); print(f"Decrescente: {L}")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Lista+operações" alt="Resultados das operações">
                <br>
                <i>Tamanho 7, soma 31, ordem crescente [1,2,3,4,5,7,9] ...</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 9 ========== -->
    <div align="justify">
        <h2>📖 EXERCÍCIO 9 – Dicionário a partir de Tabela</h2>
        
}
print(produtos.keys(), produtos.values())</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Dicionário+Python" alt="Imagem da tabela convertida">
                <br>
                <i>Chaves: ['Salgado','Lanche','Suco','Refrigerante','Doce']</i>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 10 ========== -->
<div align="justify">
        <h2>🔐 EXERCÍCIO 10 – Validação de Senha com While</h2>
        <p>Loop infinito até a senha correta <code>"676767"</code>.</p>
        <pre><code>while True:
    senha = input("Senha: ")
    if senha == "676767":
        print("Acesso liberado")
        break
    print("Senha incorreta")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Validação+senha" alt="Fluxo de tentativas">
                <br>
                <i>Somente após digitar 676767 o programa libera acesso.</i>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 11 ========== -->
    <div align="justify">
        <h2>📐 EXERCÍCIO 11 – Tabuada</h2>
        <p>Número de 1 a 10 e exibe a tabuada completa.</p>
        <pre><code>num = int(input("Número (1-10): "))
if 1 <= num <= 10:
    for i in range(1,11):
        print(f"{num} x {i} = {num*i}")
else:
    print("Fora da faixa")</code></pre>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x300?text=Tabuada+do+5" alt="Tabuada">
                <br>
                <i>Exemplo com 5: 5x1=5 ... 5x10=50</i>
            </figcaption>
        </figure>
    </div>
    <hr>

<div align="center">
        <p>📦 Repositório GitHub com todos os scripts + este README interativo.</p>
        <p>Desenvolvido conforme os critérios de <strong>clean code</strong>, <strong>raciocínio lógico</strong> e <strong>validação de entradas</strong>.</p>
    </div>
</div>
</body>
</html>
