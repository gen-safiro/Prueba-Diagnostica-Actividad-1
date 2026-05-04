/*
 * Lenguaje 1: C++
 * Polinomio (x+1)^n - Triangulo de Pascal
 */
#include <iostream>
#include <fstream>
#include <cstdlib>
#include <ctime>
#include <cmath>
#include <iomanip>
using namespace std;

double** generarTriangulo(int n) {
    int i, j;
    double** t = new double*[n + 1];
    for (i = 0; i <= n; i++) {
        t[i] = new double[i + 1];
        t[i][0] = 1.0;
        t[i][i] = 1.0;
        for (j = 1; j < i; j++)
            t[i][j] = t[i-1][j-1] + t[i-1][j];
    }
    return t;
}

void liberarTriangulo(double** t, int n) {
    int i;
    for (i = 0; i <= n; i++) delete[] t[i];
    delete[] t;
}

double potencia(double base, int exp) {
    double r = 1.0;
    int i;
    for (i = 0; i < exp; i++) r *= base;
    return r;
}

double evaluarPolinomio(double* coef, int n, double x) {
    int i;
    double total = 0.0;
    for (i = 0; i <= n; i++)
        total += coef[i] * potencia(x, i);
    return total;
}

void mostrarTriangulo(double** t, int n) {
    int i, j;
    cout << "\n--- Triangulo de Pascal ---" << endl;
    for (i = 0; i <= n; i++) {
        cout << "  (n=" << i << "): ";
        for (j = 0; j <= i; j++) {
            cout << t[i][j];
            if (j < i) cout << "  ";
        }
        cout << endl;
    }
}

void guardarResultado(double** t, double* coef, int n, double x,
                      double resultado, double tiempo) {
    int i, j;
    ofstream f("resultado.txt", ios::app);
    f << "========================================\n";
    f << "  LENGUAJE: C++\n";
    f << "========================================\n";
    f << "n = " << n << "\n\n";
    f << "--- Triangulo de Pascal (ultimas 3 filas) ---\n";
    for (i = n-2; i <= n; i++) {
        if (i < 0) continue;
        f << "  (n=" << i << "): ";
        for (j = 0; j <= i && j < 8; j++) {
            f << t[i][j];
            if (j < i && j < 7) f << "  ";
        }
        if (i > 7) f << "  ...";
        f << "\n";
    }
    f << "\n--- Primeros 8 coeficientes de (x+1)^" << n << " ---\n  [ ";
    for (i = 0; i <= n && i < 8; i++) {
        f << coef[i];
        if (i < 7) f << ",  ";
    }
    f << ",  ... ]\n";
    f << "\n--- Evaluacion f(" << x << ") = (x+1)^" << n << " ---\n";
    f << "  Resultado C++ : " << resultado << "\n";
    f << "\n--- Tiempo de ejecucion ---\n";
    f << "  C++  : " << tiempo << " segundos\n";
    f << "========================================\n\n";
    f.close();
}

int main() {
    int    n;
    double x;
    double** t;
    double*  coef;
    double   resultado, tiempo;
    clock_t  ini, fin;
    int i;

    cout << "========================================" << endl;
    cout << "  C++ - Polinomio (x+1)^n" << endl;
    cout << "========================================" << endl;

    /* Pedir n al usuario */
    do {
        cout << "Ingrese el tamano del triangulo (n >= 0): ";
        cin  >> n;
        if (n < 0)
            cout << "  [Error] n debe ser un numero no negativo." << endl;
    } while (n < 0);

    
    cout << "Ingrese el valor de x para evaluar f(x): ";
    cin  >> x;

    /* Medir tiempo de todo el proceso */
    ini = clock();
    t   = generarTriangulo(n);
    coef = t[n];
    resultado = evaluarPolinomio(coef, n, x);
    fin = clock();
    tiempo = (double)(fin - ini) / CLOCKS_PER_SEC;

    mostrarTriangulo(t, n);

    /* Mostrar polinomio y resultado */
    cout << "\n--- Coeficientes de (x+1)^" << n << " ---" << endl;
    cout << "  [ ";
    for (i = 0; i <= n && i < 8; i++) {
        cout << coef[i];
        if (i < n && i < 7) cout << ",  ";
    }
    if (n >= 8) cout << ",  ...";
    cout << " ]" << endl;

    cout << "\n--- Evaluacion paso a paso de f(" << x << ") ---" << endl;
    double acumulado = 0.0;
    for (i = 0; i <= n; i++) {
        double xpow   = potencia(x, i);
        double termino = coef[i] * xpow;
        acumulado += termino;
        cout << "  Termino x^" << i << ": "
             << coef[i] << " * " << x << "^" << i
             << " = " << termino << endl;
    }

    cout << "\n========================================" << endl;
    cout << "  f(" << x << ") = " << resultado << endl;
    cout << fixed;
    cout.precision(6);
    cout << "  Tiempo de ejecucion: " << tiempo << " segundos" << endl;
    cout << "========================================" << endl;

    guardarResultado(t, coef, n, x, resultado, tiempo);
    cout << "Resultado guardado en resultado.txt" << endl;

    liberarTriangulo(t, n);
    system("pause");
    return 0;
}