var readline = require('readline-sync');
function operationQuestion() {
      operator = readline.question('Que operacion le gustaria hacer?'
          +'\nOpciones disponibles:'
          +'\nSuma ('+ operacion[0]+')'
          +'\nResta ('+ operacion[1]+')'
          +'\nMultiplicacion ('+ operacion[2]+')'
          +'\nDivision ('+ operacion[3]+')\n '
          );
}
  operationQuestion()