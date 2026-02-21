# chess-movement-c
Movimentação de Peças de Xadrez

git clone https://github.com/seu-usuario/chess-movement-c.git
cd chess-movement-c

#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

typedef struct {
    int x;
    int y;
} Position;

int validRookMove(Position from, Position to) {
    return (from.x == to.x || from.y == to.y);
}

int validBishopMove(Position from, Position to) {
    return abs(from.x - to.x) == abs(from.y - to.y);
}

int validKnightMove(Position from, Position to) {
    int dx = abs(from.x - to.x);
    int dy = abs(from.y - to.y);
    return (dx == 2 && dy == 1) || (dx == 1 && dy == 2);
}

int validQueenMove(Position from, Position to) {
    return validRookMove(from, to) || validBishopMove(from, to);
}

int isOnBoard(Position p) {
    return p.x >= 1 && p.x <= 8 && p.y >= 1 && p.y <= 8;
}

int main() {
    Position from, to;
    char piece;

    printf("Digite a peça (R=Rook,T=Knight,B=Bishop,Q=Queen): ");
    scanf(" %c", &piece);
    piece = toupper(piece);

    printf("Posição inicial (linha coluna): ");
    scanf("%d %d", &from.x, &from.y);

    printf("Posição destino (linha coluna): ");
    scanf("%d %d", &to.x, &to.y);

    if (!isOnBoard(from) || !isOnBoard(to)) {
        printf("Movimento fora do tabuleiro!\n");
        return 1;
    }

    int valid = 0;
    switch (piece) {
        case 'R': valid = validRookMove(from, to); break;
        case 'B': valid = validBishopMove(from, to); break;
        case 'T': valid = validKnightMove(from, to); break;
        case 'Q': valid = validQueenMove(from, to); break;
        default: printf("Peça inválida!\n"); return 1;
    }

    if (valid)
        printf("Movimento VÁLIDO para %c\n", piece);
    else
        printf("Movimento INVÁLIDO para %c\n", piece);

    return 0;
}


