# Desafio 2: relatório

**Aluno(a): Fabrício Tonetto Londero**

## 1. Execução do pipeline

Cole o endereço da execução verde na aba **Actions** (a do commit do endpoint):

**Link:** https://github.com/Ernakh/mlops-facens/actions/runs/47711575383

| Job | Duração |
|---|---|
| `testes` | 29 s |
| `imagem` | 1 min 23 s |

## 2. Imagem publicada

Em **Packages**, abra a imagem e copie o nome e a tag do commit (7 caracteres):

**Imagem:** `ghcr.io/ernakh/mlops-facens:3708dc2`

## 3. O endpoint na imagem publicada

Cole a resposta do `curl` do passo 4:

```json
{
  "cnt": [55, 29, 17, 13, 11, 41, 173, 486, 707, 340, 206, 228, 296, 271, 253, 278, 451, 871, 851, 607, 447, 328, 251, 163],
  "total": 7373,
  "model_version": "1"
}
```

## 4. Complete a tabela

| | Valor |
|---|---:|
| Total previsto para 15/08/2012 | 7.373 aluguéis |
| Hora com mais aluguéis previstos | 17h, com 871 aluguéis |
| `model_version` | `1` |


