Welcome to the HIBA wiki!
#include <stdio.h >
#define MAX_SIZE 100 // Taille maximale pour les tableaux A et B

int main() {
    int n, m, i;
    int A[MAX_SIZE], B[MAX_SIZE];
    printf("Entrez la dimension de A (n): ");
    scanf("%d", &n);
    printf("Entrez la dimension de B (m): ");
    scanf("%d", &m);
    if(n + m > MAX_SIZE) {
        printf("La somme des dimensions dépasse la taille maximale autorisée.\n");
     
    }
    printf("Entrez les éléments du tableau A:\n");
    for(i = 0; i < n; i++) {
        scanf("%d", &A[i]);
    }
    printf("Entrez les éléments du tableau B:\n");
    for(i = 0; i < m; i++) {
        scanf("%d", &B[i]);
    }

    for(i = 0; i < m; i++) {
        A[n + i] = B[i];
    }

    printf("Le tableau A après ajout des éléments de B est:\n");
    for(i = 0; i < n + m; i++) {
        printf("%d ", A[i]);
    }
    printf("\n");

    return 0;
}