# Atividade prática sobre uso de LLMs
## Utilizando o Gemini para treinar uso de IA
A atividade está sendo realizada no dia 1º de dezembro, e o modelo utilizado é o Gemini Hydrogen. Possuo o plano plus do google para estudantes, o que disponibiliza maior taxa de uso dos modelos dos modelos gratuitos (Gemini Flash e Hydrogen), além de haver alguns outros benefícios como tarefas planejadas pelo Gemini. 

## Explicação conceitual

link da conversa com o Gemini: https://share.gemini.google/rBbSv85Vkgtn

Eu pedi para o Gemini Hydrogen (na capacidade de pensamento "low") para explicar o que é um compilador. Perguntei exatamente "O que é o compilador de uma linguagem de programação?", e a IA respondeu de forma correta abrangente, dizendo como um compilador se comporta na maioria das linguagens, bem como desenhou uma tabela de comparação entre compiladores e interpretadores.

Na segunda pergunta perguntei:
_"O que é o compilador de uma linguagem de programação? Explique agora para alguém como eu, que já programa em c, que sabe o papel do compilador de traduzir a linguagem de mais alto nível, abstrata, do c para as instruções que o processador aceita, mas agora explique como o gcc faz isso? É por recursão pelos operadores de menor procedencia? Explique de uma maneira que um estudante de ciência da computação de primeiro semestre entenda."_

A resposta foi mais precisa e complexa, contendo exemplos de recursão no compilador, e uma explicação de cada etapa de compilação do gcc (Gnu Compiler Collection). Percebo que quando mais contexto é dado à IA, mais precisa e eficaz é a resposta gerada.

## Geração de código
Em seguida, pedi para o Gemini:
_"faça um programa simples do jogo da cobrinha "snake" na linguagem e maneira que preferir."_

O seguinte codigo em python foi gerado:
```
import curses
import random


def main(stdscr):
    # Configurações iniciais do terminal
    curses.curs_set(0)  # Esconde o cursor
    stdscr.nodelay(1)  # Não trava esperando tecla
    stdscr.timeout(100)  # Velocidade do jogo (ms por frame)

    altura, largura = stdscr.getmaxyx()
    # Área jogável com margem para a borda
    box = [[3, 3], [altura - 3, largura - 3]]

    # Posição inicial da cobra (centro da tela) e direção
    cobra = [
        [altura // 2, largura // 2 + 1],
        [altura // 2, largura // 2],
        [altura // 2, largura // 2 - 1],
    ]
    direcao = curses.KEY_RIGHT
    pontuacao = 0

    def gerar_comida():
        while True:
            pos = [
                random.randint(box[0][0] + 1, box[1][0] - 1),
                random.randint(box[0][1] + 1, box[1][1] - 1),
            ]
            if pos not in cobra:
                return pos

    comida = gerar_comida()

    while True:
        stdscr.clear()

        # Desenha a borda e o placar
        for y in range(box[0][0], box[1][0] + 1):
            stdscr.addch(y, box[0][1], "#")
            stdscr.addch(y, box[1][1], "#")
        for x in range(box[0][1], box[1][1] + 1):
            stdscr.addch(box[0][0], x, "#")
            stdscr.addch(box[1][0], x, "#")

        stdscr.addstr(1, 3, f" Pontuação: {pontuacao} | Use as setas (Q para sair) ")

        # Desenha a comida e a cobra
        stdscr.addch(comida[0], comida[1], "*")
        for i, parte in enumerate(cobra):
            stdscr.addch(parte[0], parte[1], "@" if i == 0 else "o")

        # Captura entrada do teclado
        tecla = stdscr.getch()
        if tecla in (ord("q"), ord("Q")):
            break

        opostos = {
            curses.KEY_UP: curses.KEY_DOWN,
            curses.KEY_DOWN: curses.KEY_UP,
            curses.KEY_LEFT: curses.KEY_RIGHT,
            curses.KEY_RIGHT: curses.KEY_LEFT,
        }
        if tecla in opostos and tecla != opostos[direcao]:
            direcao = tecla

        # Calcula a nova posição da cabeça
        cabeca = [cobra[0][0], cobra[0][1]]
        if direcao == curses.KEY_UP:
            cabeca[0] -= 1
        elif direcao == curses.KEY_DOWN:
            cabeca[0] += 1
        elif direcao == curses.KEY_LEFT:
            cabeca[1] -= 1
        elif direcao == curses.KEY_RIGHT:
            cabeca[1] += 1

        # Verifica colisões com paredes ou com o próprio corpo
        bateu_parede = (
            cabeca[0] <= box[0][0]
            or cabeca[0] >= box[1][0]
            or cabeca[1] <= box[0][1]
            or cabeca[1] >= box[1][1]
        )
        if bateu_parede or cabeca in cobra:
            stdscr.addstr(
                altura // 2, largura // 2 - 5, f"GAME OVER! Pontos: {pontuacao}"
            )
            stdscr.nodelay(0)
            stdscr.getch()
            break

        cobra.insert(0, cabeca)

        # Verifica se comeu a comida
        if cabeca == comida:
            pontuacao += 10
            comida = gerar_comida()
        else:
            cobra.pop()  # Remove a cauda se não cresceu

        stdscr.refresh()


if __name__ == "__main__":
    curses.wrapper(main)
```

O codigo é uma implementação do clássico "jogo da cobrinha" (snake) em python. O Gemini utilizou a biblioteca "curses" para gera uma interface de texto onde o jogo ocorre. O código é simples, bem comentado, é separado em várias funções simples de enteder e cujos nomes fazem sentido (gerar_comida(), bateu_parede). Basta uma rápida lida na documentação da "curses" para compreender o código inteiramente.

### Modificando o prompt do código...
Em seguida, eu pedi:
_"Refaça o jogo snakes agora em c utilizando a biblioteca raylib. Mantenha o código o mais simples possível e, como de costume, adicione comentários relevantes que expliquem o código. Implemente o jogo numa grade de quadrados, com cada elemento (corpo da cobra, paredes, comida) sendo um conjunto de quadrados na grade."_

```
O Gemini gerou:
#include "raylib.h"
#include <stdbool.h>

// Configurações da grade e da janela
#define TAMANHO_CELULA 25
#define COLUNAS 32
#define LINHAS 24
#define MAX_COBRA (COLUNAS * LINHAS)

// Estrutura simples para representar uma coordenada na grade (não em pixels)
typedef struct {
    int x;
    int y;
} Celula;

int main(void) {
    // Inicializa a janela multiplicando o tamanho da grade pelo tamanho de cada quadrado
    InitWindow(COLUNAS * TAMANHO_CELULA, LINHAS * TAMANHO_CELULA, "Snake - Raylib");
    SetTargetFPS(60);

    // Estado inicial da cobra (armazenada como um vetor de células)
    Celula cobra[MAX_COBRA];
    int tamanhoCobra = 3;
    for (int i = 0; i < tamanhoCobra; i++) {
        cobra[i] = (Celula){ COLUNAS / 2 - i, LINHAS / 2 };
    }

    // Vetor de direção (começa indo para a direita: x + 1, y + 0)
    Celula direcao = { 1, 0 };
    Celula proximaDirecao = { 1, 0 };

    // Posição inicial da comida (dentro da área interna, longe das paredes)
    Celula comida = {
        GetRandomValue(1, COLUNAS - 2),
        GetRandomValue(1, LINHAS - 2)
    };

    float timerMovimento = 0.0f;
    float intervaloMovimento = 0.12f; // Tempo em segundos entre cada passo da cobra
    bool gameOver = false;

    while (!WindowShouldClose()) {
        // --- 1. ENTRADA (INPUT) ---
        // Usamos 'proximaDirecao' para evitar que dois cliques rápidos no mesmo frame
        // façam a cobra inverter 180 graus e bater em si mesma
        if ((IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W)) && direcao.y == 0) {
            proximaDirecao = (Celula){ 0, -1 };
        } else if ((IsKeyPressed(KEY_DOWN) || IsKeyPressed(KEY_S)) && direcao.y == 0) {
            proximaDirecao = (Celula){ 0, 1 };
        } else if ((IsKeyPressed(KEY_LEFT) || IsKeyPressed(KEY_A)) && direcao.x == 0) {
            proximaDirecao = (Celula){ -1, 0 };
        } else if ((IsKeyPressed(KEY_RIGHT) || IsKeyPressed(KEY_D)) && direcao.x == 0) {
            proximaDirecao = (Celula){ 1, 0 };
        }

        // Reinicia o jogo ao apertar R após perder
        if (gameOver && IsKeyPressed(KEY_R)) {
            tamanhoCobra = 3;
            for (int i = 0; i < tamanhoCobra; i++) {
                cobra[i] = (Celula){ COLUNAS / 2 - i, LINHAS / 2 };
            }
            direcao = (Celula){ 1, 0 };
            proximaDirecao = (Celula){ 1, 0 };
            gameOver = false;
        }

        // --- 2. ATUALIZAÇÃO DA LÓGICA (UPDATE) ---
        if (!gameOver) {
            timerMovimento += GetFrameTime();

            if (timerMovimento >= intervaloMovimento) {
                timerMovimento = 0.0f;
                direcao = proximaDirecao;

                // Desloca o corpo de trás para frente: cada segmento assume a posição do anterior
                for (int i = tamanhoCobra - 1; i > 0; i--) {
                    cobra[i] = cobra[i - 1];
                }

                // Move a cabeça (índice 0) na direção atual
                cobra[0].x += direcao.x;
                cobra[0].y += direcao.y;

                // Verifica colisão com as paredes (bordas da grade: 0 e MAX - 1)
                if (cobra[0].x <= 0 || cobra[0].x >= COLUNAS - 1 ||
                    cobra[0].y <= 0 || cobra[0].y >= LINHAS - 1) {
                    gameOver = true;
                }

                // Verifica colisão da cabeça com o próprio corpo
                for (int i = 1; i < tamanhoCobra; i++) {
                    if (cobra[0].x == cobra[i].x && cobra[0].y == cobra[i].y) {
                        gameOver = true;
                    }
                }

                // Verifica se comeu a comida
                if (cobra[0].x == comida.x && cobra[0].y == comida.y) {
                    if (tamanhoCobra < MAX_COBRA) {
                        // O novo segmento nasce na mesma posição da ponta da cauda
                        cobra[tamanhoCobra] = cobra[tamanhoCobra - 1];
                        tamanhoCobra++;
                    }

                    // Gera nova comida garantindo que não caia em cima da cobra
                    bool posicaoValida = false;
                    while (!posicaoValida) {
                        comida.x = GetRandomValue(1, COLUNAS - 2);
                        comida.y = GetRandomValue(1, LINHAS - 2);
                        posicaoValida = true;

                        for (int i = 0; i < tamanhoCobra; i++) {
                            if (comida.x == cobra[i].x && comida.y == cobra[i].y) {
                                posicaoValida = false;
                                break;
                            }
                        }
                    }
                }
            }
        }

        // --- 3. RENDERIZAÇÃO (DRAW) ---
        BeginDrawing();
        ClearBackground(RAYWHITE);

        // Desenha as paredes nas bordas da grade
        for (int x = 0; x < COLUNAS; x++) {
            for (int y = 0; y < LINHAS; y++) {
                if (x == 0 || x == COLUNAS - 1 || y == 0 || y == LINHAS - 1) {
                    DrawRectangle(x * TAMANHO_CELULA, y * TAMANHO_CELULA,
                                  TAMANHO_CELULA, TAMANHO_CELULA, DARKGRAY);
                } else {
                    // Linhas sutis para visualizar a grade
                    DrawRectangleLines(x * TAMANHO_CELULA, y * TAMANHO_CELULA,
                                       TAMANHO_CELULA, TAMANHO_CELULA, Fade(LIGHTGRAY, 0.4f));
                }
            }
        }

        // Desenha a comida (com 1px de margem interna para destaque)
        DrawRectangle(comida.x * TAMANHO_CELULA + 1, comida.y * TAMANHO_CELULA + 1,
                      TAMANHO_CELULA - 2, TAMANHO_CELULA - 2, RED);

        // Desenha a cobra (cabeça em verde escuro, corpo em verde claro)
        for (int i = 0; i < tamanhoCobra; i++) {
            Color cor = (i == 0) ? DARKGREEN : GREEN;
            DrawRectangle(cobra[i].x * TAMANHO_CELULA + 1, cobra[i].y * TAMANHO_CELULA + 1,
                          TAMANHO_CELULA - 2, TAMANHO_CELULA - 2, cor);
        }

        // Placar e mensagem de Game Over
        DrawText(TextFormat("Pontos: %d", (tamanhoCobra - 3) * 10), 10, 4, 18, WHITE);

        if (gameOver) {
            DrawRectangle(0, 0, GetScreenWidth(), GetScreenHeight(), Fade(BLACK, 0.6f));
            DrawText("GAME OVER", GetScreenWidth() / 2 - 110, GetScreenHeight() / 2 - 30, 36, WHITE);
            DrawText("Pressione R para reiniciar", GetScreenWidth() / 2 - 125, GetScreenHeight() / 2 + 15, 20, LIGHTGRAY);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
```
comando de compilação para linux com raylib instalada: gcc snake.c -o snake -lraylib -lGL -lm -lpthread -ldl -lrt -lX11 

A segunda resposta foi bem mais precisa e seguiu bem as definições do usuário.

### Declaração uso de IA

Este trabalho utilizou uma ferramenta de IA generativa para auxiliar na geração de explicações e exemplos de código.

As respostas foram revisadas, testadas e verificadas pelo(a) autor(a) antes de serem incluídas no relatório.

