## Pipeline simplificada de execução:

1. Lê o input;
2. Divide o input em **palavras** e **operadores**, usando **quotation rules**;
3. Parseia em **comandos** e **construtos**;
4. Remove **significado especial** de algumas **palavras** e **caracteres**;   (vou chutar que se trata do escaping: contrabarra)
5. Expande **palavras** e **chars** expansíveis;
6. Redireciona **input** e **output** como necessário;
7. Executa o **comando** especificado;
8. Espera pelo **status de saída**;
9. Faz o **status de saída** ficar **avaliável** para inspeção;

