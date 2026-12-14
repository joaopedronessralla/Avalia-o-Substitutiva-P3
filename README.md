#include <stdio.h>
#include "estoque.h"
#include "relatorios.h"

static void exibirMenu(void) {
    printf("\n========================================\n");
    printf(" SISTEMA DE CONTROLE DE ESTOQUE\n");
    printf("========================================\n");
    printf(" 1 - Cadastrar material\n");
    printf(" 2 - Listar materiais\n");
    printf(" 3 - Pesquisar material\n");
    printf(" 4 - Consultar estoque\n");
    printf(" 5 - Registrar entrada\n");
    printf(" 6 - Registrar saida\n");
    printf(" 7 - Historico de movimentacoes\n");
    printf(" 8 - Relatorio financeiro\n");
    printf(" 9 - Relatorio geral do estoque\n");
    printf("10 - Movimentacoes por mes\n");
    printf("11 - Estatisticas do estoque\n");
    printf(" 0 - Encerrar sistema\n");
    printf("----------------------------------------\n");
    printf("Escolha uma opcao: ");
}

int main(void) {
    int opcao;
    do {
         exibirMenu();
        if (scanf("%d", &amp; opcao) != 1) {
            printf("\nEntrada invalida. Digite um numero.\n");
            while (getchar() != '\n') { }
            opcao = -1;
            continue;
 }

 switch (opcao) {
    case 1:
        cadastrarMaterial();
        break;
    case 2:
        listarMateriais();
        break;
    case 3:
        pesquisarMaterial();
        break;
    case 4:
        consultarEstoque();
        break;
    case 5:
        registrarEntrada();
        break;
    case 6:
        registrarSaida();
        break;
    case 7:
        exibirHistorico();
        break;
    case 8:
        relatorioFinanceiro();
        break;
    case 9:
        relatorioEstoque();
        break;
    case 10:
        relatorioMovimentacoesMensais();
        break;
     case 11:
         estatisticasEstoque();
         break;
     case 0:
         printf("\nSistema encerrado. Os dados desta execucao foram mantidos apenas em memoria.\n");
         break;
     default:
         printf("\nOpcao inexistente. Tente novamente.\n");
         break;
     }
 } while (opcao != 0);
       return 0;
}
#ifndef ESTOQUE_H
#define ESTOQUE_H

#define MAX_MATERIAIS 100
#define MAX_MOVIMENTACOES 500
#define TAM_NOME 50
#define TAM_CATEGORIA 30
#define MESES 12

typedef struct {
    int codigo;
    char nome[TAM_NOME];
    char categoria[TAM_CATEGORIA];
    int quantidade;
    float valorUnitario;
} Material;

typedef struct {
    int codigoMaterial;
    int tipo; 
    int quantidade;
    int mes;
} Movimentacao;

extern Material materiais[MAX_MATERIAIS];
extern Movimentacao historico[MAX_MOVIMENTACOES];
extern int totalMateriais;
extern int totalMovimentacoes;
extern int movimentacoesMensais[MAX_MATERIAIS][MESES];

int localizarMaterial(int codigo);
void cadastrarMaterial(void);
void listarMateriais(void);
void pesquisarMaterial(void);
void consultarEstoque(void);
void atualizarMaterial(Material *material, int quantidade, int tipo);
void registrarEntrada(void);
void registrarSaida(void);
void exibirHistorico(void);

#endif

#include <stdio.h>
#include "estoque.h"

Material materiais[MAX_MATERIAIS];
Movimentacao historico[MAX_MOVIMENTACOES];
int totalMateriais = 0;
int totalMovimentacoes = 0;
int movimentacoesMensais[MAX_MATERIAIS][MESES] = {{0}};

int localizarMaterial(int codigo) {
    int i;

    for (i = 0; i &lt; totalMateriais; i++) {
        if (materiais[i].codigo == codigo) {
            return i;
         }
     }

    return -1;
}

void cadastrarMaterial(void) {
    Material novo;

    if (totalMateriais &gt;= MAX_MATERIAIS) {
        printf("\nLimite de materiais atingido.\n");
        return;
    }

    printf("\n--- CADASTRO DE MATERIAL ---\n");
    printf("Codigo numerico: ");
    if (scanf("%d", &amp;novo.codigo) != 1) {
        printf("Codigo invalido.\n");
        while (getchar() != '\n') { }
        return;
     }
     if (novo.codigo &lt;= 0 || localizarMaterial(novo.codigo) != -1) {
         printf("Codigo invalido ou ja cadastrado.\n");
         return;
     }
     printf("Nome (ate 49 caracteres): ");
     scanf(" %49[^\n]", novo.nome);

     printf("Categoria (ate 29 caracteres): ");
     scanf(" %29[^\n]", novo.categoria);

     printf("Quantidade inicial: ");
     if (scanf("%d", &amp;novo.quantidade) != 1 || novo.quantidade &lt; 0) {
         printf("Quantidade invalida.\n");
         while (getchar() != '\n') { }
         return;
      }
     printf("Valor unitario: ");
     if (scanf("%f", &amp;novo.valorUnitario) != 1 || novo.valorUnitario &lt; 0) {
         printf("Valor invalido.\n");
         while (getchar() != '\n') { }
         return;
      }

     materiais[totalMateriais] = novo;
     totalMateriais++;
     printf("\nMaterial cadastrado com sucesso.\n");
}

void listarMateriais(void) {
    int i;

    printf("\n--- MATERIAIS CADASTRADOS ---\n");

    if (totalMateriais == 0) {
        printf("Nenhum material cadastrado.\n");
        return;
    }

    for (i = 0; i &lt; totalMateriais; i++) {
         printf("\nCodigo: %d\n", materiais[i].codigo);
         printf("Nome: %s\n", materiais[i].nome);
         printf("Categoria: %s\n", materiais[i].categoria);
         printf("Quantidade: %d\n", materiais[i].quantidade);
         printf("Valor unitario: R$ %.2f\n", materiais[i].valorUnitario);
    }
}

void pesquisarMaterial(void) {
    int codigo;
    int indice;

    printf("\nCodigo do material: ");
    if (scanf("%d", &amp;codigo) != 1) {
        printf("Codigo invalido.\n");
        while (getchar() != '\n') { }
        return;
    }

    indice = localizarMaterial(codigo);

    if (indice == -1) {
        printf("Material nao encontrado.\n");
    } else {
        printf("\nMaterial encontrado:\n");
        printf("Codigo: %d\n", materiais[indice].codigo);
        printf("Nome: %s\n", materiais[indice].nome);
        printf("Categoria: %s\n", materiais[indice].categoria);
        printf("Quantidade: %d\n", materiais[indice].quantidade);
        printf("Valor unitario: R$ %.2f\n", materiais[indice].valorUnitario);
    }
}
void consultarEstoque(void) {
    int codigo;
    int indice;

    printf("\nCodigo do material: ");
    if (scanf("%d", &amp;codigo) != 1) {
        printf("Codigo invalido.\n");
        while (getchar() != '\n') { }
        return;
     }

     indice = localizarMaterial(codigo);

     if (indice == -1) {
         printf("Material nao encontrado.\n");
     } else {
         printf("\nEstoque de %s: %d unidade(s).\n",
                materiais[indice].nome, materiais[indice].quantidade);
         if (materiais[indice].quantidade == 0) {
             printf("Situacao: sem estoque.\n");
         } else if (materiais[indice].quantidade &lt;= 5) {
             printf("Situacao: estoque baixo.\n");
         } else {
             printf("Situacao: estoque disponivel.\n");
          }
     }
}

#include &lt;stdio.h&gt;
#include "estoque.h"

void atualizarMaterial(Material *material, int quantidade, int tipo) {
    if (tipo == 1) {
        material-&gt;quantidade = material-&gt;quantidade + quantidade;
    } else if (tipo == 2) {
        material-&gt;quantidade = material-&gt;quantidade - quantidade;
    }
}

static void registrarMovimentacao(int tipo) {
   int codigo;
   int quantidade;
   int mes;
   int indice;

   if (totalMovimentacoes &gt;= MAX_MOVIMENTACOES) {
       printf("\nLimite do historico atingido.\n");
       return;
   }

   printf("\nCodigo do material: ");
   if (scanf("%d", &amp;codigo) != 1) {
       printf("Codigo invalido.\n");
       while (getchar() != '\n') { }
       return;
   }

   indice = localizarMaterial(codigo);
   if (indice == -1) {
       printf("Material nao encontrado.\n");
       return;
   }

   printf("Quantidade: ");
   if (scanf("%d", &amp;quantidade) != 1 || quantidade &lt;= 0) {
       printf("Informe uma quantidade maior que zero.\n");
       while (getchar() != '\n') { }
       return;
   }

   if (tipo == 2 &amp;&amp; quantidade &gt; materiais[indice].quantidade) {
       printf("Operacao cancelada: estoque insuficiente.\n");
       return;
   }

   printf("Mes da movimentacao (1 a 12): ");
   if (scanf("%d", &amp;mes) != 1 || mes &lt; 1 || mes &gt; 12) {
       printf("Mes invalido.\n");
       while (getchar() != '\n') { }
       return;
   }

   atualizarMaterial(&amp;materiais[indice], quantidade, tipo);

   historico[totalMovimentacoes].codigoMaterial = codigo;
   historico[totalMovimentacoes].tipo = tipo;
   historico[totalMovimentacoes].quantidade = quantidade;
   historico[totalMovimentacoes].mes = mes;
   totalMovimentacoes++;

   movimentacoesMensais[indice][mes - 1] =
       movimentacoesMensais[indice][mes - 1] + quantidade;

   if (tipo == 1) {
       printf("Entrada registrada com sucesso.\n");
   } else {
       printf("Saida registrada com sucesso.\n");
   }
}

void registrarEntrada(void) {
    registrarMovimentacao(1);
}

void registrarSaida(void) {
    registrarMovimentacao(2);
}
void exibirHistorico(void) {
    int i;
    int indice;

    printf("\n--- HISTORICO DE MOVIMENTACOES ---\n");

    if (totalMovimentacoes == 0) {
        printf("Nenhuma movimentacao registrada.\n");
        return;
    }
    for (i = 0; i &lt; totalMovimentacoes; i++) {
         indice = localizarMaterial(historico[i].codigoMaterial);

         printf("\nRegistro %d\n", i + 1);
         printf("Codigo: %d\n", historico[i].codigoMaterial);

         if (indice != -1) {
             printf("Material: %s\n", materiais[indice].nome);
         }
         if (historico[i].tipo == 1) {
             printf("Tipo: Entrada\n");
         } else {
             printf("Tipo: Saida\n");
         }

         printf("Quantidade: %d\n", historico[i].quantidade);
         printf("Mes: %d\n", historico[i].mes);
     }
}

#ifndef RELATORIOS_H
#define RELATORIOS_H

void relatorioFinanceiro(void);
void relatorioEstoque(void);
void relatorioMovimentacoesMensais(void);
void estatisticasEstoque(void);

#endif

#include &lt;stdio.h&gt;
#include "estoque.h"
#include "relatorios.h"

void relatorioFinanceiro(void) {
    int i;
    float valorTotal = 0.0f;

    printf("\n--- RELATORIO FINANCEIRO ---\n");

    for (i = 0; i &lt; totalMateriais; i++) {
         float subtotal = materiais[i].quantidade * materiais[i].valorUnitario;
         printf("%s: R$ %.2f\n", materiais[i].nome, subtotal);
         valorTotal = valorTotal + subtotal;
 }

    printf("\nValor total estimado do estoque: R$ %.2f\n", valorTotal);
}
void relatorioEstoque(void) {
    int i;
    int totalUnidades = 0;
    int semEstoque = 0;
    int estoqueBaixo = 0;

    printf("\n--- RELATORIO DE ESTOQUE ---\n");

    for (i = 0; i &lt; totalMateriais; i++) {
         totalUnidades = totalUnidades + materiais[i].quantidade;

         if (materiais[i].quantidade == 0) {
             semEstoque++;
         } else if (materiais[i].quantidade &lt;= 5) {
              estoqueBaixo++;
         }
     }

     printf("Materiais cadastrados: %d\n", totalMateriais);
     printf("Unidades disponiveis: %d\n", totalUnidades);
     printf("Materiais sem estoque: %d\n", semEstoque);
     printf("Materiais com estoque baixo: %d\n", estoqueBaixo);
}

void relatorioMovimentacoesMensais(void) {
    int i;
    int mes;
    int totalMes;

    printf("\n--- MOVIMENTACOES POR MES ---\n");

    for (mes = 0; mes &lt; MESES; mes++) {
         totalMes = 0;

         for (i = 0; i &lt; totalMateriais; i++) {
              totalMes = totalMes + movimentacoesMensais[i][mes];
         }

         printf("Mes %d: %d unidade(s) movimentada(s).\n", mes + 1, totalMes);
     }
}

void estatisticasEstoque(void) {
    int i;
    int maiorIndice = -1;
    int menorIndice = -1;
    int totalUnidades = 0;

    printf("\n--- ESTATISTICAS DO ESTOQUE ---\n");

    if (totalMateriais == 0) {
        printf("Cadastre materiais para gerar estatisticas.\n");
        return;
    }

    for (i = 0; i &lt; totalMateriais; i++) {
        totalUnidades = totalUnidades + materiais[i].quantidade;

        if (maiorIndice == -1 ||
            materiais[i].quantidade &gt; materiais[maiorIndice].quantidade) {
            maiorIndice = i;
        }

        if (menorIndice == -1 ||
            materiais[i].quantidade &lt; materiais[menorIndice].quantidade) {
            menorIndice = i;
        }
     }

     printf("Total de unidades: %d\n", totalUnidades);
     printf("Maior estoque: %s (%d unidades)\n",
             materiais[maiorIndice].nome, materiais[maiorIndice].quantidade);
     printf("Menor estoque: %s (%d unidades)\n",
             materiais[menorIndice].nome, materiais[menorIndice].quantidade);
     printf("Movimentacoes registradas: %d\n", totalMovimentacoes);
}
