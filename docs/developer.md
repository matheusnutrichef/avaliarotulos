# Guia do desenvolvedor

## Arquivos

- `index.html`: interface, estilos e pontuacao local;
- `README.md`: instrucoes para acessar e usar o site.

Nao ha backend, API ou dependencias de pacote. O site funciona como conteudo
estatico no GitHub Pages ou em um servidor HTTP local:

```sh
python3 -m http.server 4173
```

Abra `http://localhost:4173/` enquanto o servidor estiver ativo.

## Comportamento

Os campos nutricionais sao inseridos manualmente. Fotos sao carregadas apenas
para previsualizacao (no maximo duas); nao ha OCR, upload nem processamento de
imagem. A pontuacao e calculada no navegador por `scoreProduct` em `index.html`.
Os limites de alto teor implementados sao 15 g de acucar, 6 g de gordura
saturada e 600 mg de sodio por 100 g para solidos, e metade desses valores por
100 ml para liquidos.

Preferencias e historico de ate 20 produtos usam `localStorage` neste
navegador. Nao armazene credenciais ou dados sensiveis no cliente.
