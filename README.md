<!DOCTYPE html>
<html lang="pt-br">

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
    <img src="https://placehold.co/800x200?text=Execução+Exercício+3" alt="Nome em escada">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 4 ========== -->
    <div align="justify">
        <h2>🌀 EXERCÍCIO 4 – Sequência de Fibonacci</h2>
        <p>Geração do n-ésimo termo a partir da soma dos dois últimos.</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Fibonacci+Termos" alt="Sequência de Fibonacci">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 5 ========== -->
    <div align="justify">
        <h2>✅ EXERCÍCIO 5 – Validação de Dados</h2>
        <p>Valida com <code>while True</code> e <code>break</code>: nome (>3), idade (0-150), salário (>0), sexo (f/m), estado civil (s/c/v/d).</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x250?text=Validação+contínua" alt="Loop de validação">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 6 ========== -->
    <div align="justify">
        <h2>🔍 EXERCÍCIO 6 – Número Primo</h2>
        <p>Verifica divisibilidade até a raiz quadrada do número.</p
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Número+Primo" alt="Resultado para 17 e 18">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 7 ========== -->
    <div align="justify">
        <h2>❗ EXERCÍCIO 7 – Fatorial com FOR</h2>
        <p>Acumulador multiplicativo.</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Fatorial" alt="Cálculo fatorial">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 8 ========== -->
    <div align="justify">
        <h2>📊 EXERCÍCIO 8 – Operações com Lista</h2>
        <p>Lista L = [5, 7, 2, 9, 4, 1, 3]. Funções <code>len(), max(), min(), sum(), sort(), reverse()</code>.</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Lista+operações" alt="Resultados das operações">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 9 ========== -->
    <div align="justify">
        <h2>📖 EXERCÍCIO 9 – Dicionário a partir de Tabela</h2>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Dicionário+Python" alt="Imagem da tabela convertida">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
<!-- ========== EXERCÍCIO 10 ========== -->
<div align="justify">
        <h2>🔐 EXERCÍCIO 10 – Validação de Senha com While</h2>
        <p>Loop infinito até a senha correta <code>"676767"</code>.</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x200?text=Validação+senha" alt="Fluxo de tentativas">
                <br>
            </figcaption>
        </figure>
    </div>
    <hr>
 <!-- ========== EXERCÍCIO 11 ========== -->
    <div align="justify">
        <h2>📐 EXERCÍCIO 11 – Tabuada</h2>
        <p>Número de 1 a 10 e exibe a tabuada completa.</p>
        <figure>
            <figcaption>
                <img src="https://placehold.co/800x300?text=Tabuada+do+5" alt="Tabuada">
                <br>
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
