## Link para o vídeo com a explicação dos conceitos apreendidos de Orientação a Objetos por meio da Animação Alice

[[text](url)](https://youtu.be/nzGX40K-WvU?si=A0j57mj7O1sapu76)

## Diagrama de Classes

![alice3](https://github.com/user-attachments/assets/e719280a-3f80-4f44-8350-365b033edc75)

## Abstração e Modularização

### Abstração:
  Cada personagem (exemplo: Classe: Esquilo, Classe: Coruja) será modelado como um objeto com propriedades específicas (cor, tamanho, velocidade) e métodos (mover, falar).

  Cenários serão abstraídos como classes (exemplo: Classe: Floresta, Classe: TerrenoÁrido) com atributos de iluminação, textura e objetos contidos.

### Modularização:

  Dividir a animação em módulos independentes por cena (usa cenaAtual de ComtroladorCena para definir qual cena está).

  Criar métodos reutilizáveis para ações comuns (exemplo: avancarCena()).

## Encapsulamento

### Ocultação de Informações:

  Propriedades internas dos objetos (exemplo: nivelEnergia do Chip) serão privadas, acessíveis apenas por métodos públicos (exemplo: getEnergiaAtual(), setEnergiaAtual()).

  Métodos complexos de animação (exemplo: crescerArvore()) serão encapsulados em classes específicas, expondo apenas interfaces simples.

## Hierarquia e Herança

### Hierarquia de Classes:

  Criar uma classe base Personagem com atributos comuns (posição, rotação) e métodos (mover, girar).

  Classes derivadas: Esquilo extends Personagem, Coruja extends Personagem, Pardal extends Personagem.

### Herança:

  Métodos genéricos (exemplo: mover()) são herdados da classe base, mas podem ser sobrescritos (ex: Esquilo.mover() com agilidade maior).

## Typing (Tipagem) e Polimorfismo

### Tipagem Forte:
  Definir tipos claros para parâmetros e retornos (exemplo: mover(destino: Point, velocidade: Float)).

### Polimorfismo:
  Tratar personagens genericamente como Personagem em métodos comuns (exemplo: adcionarPersonagem(personagem: Personagem)).

  Sobrescrever métodos específicos (ex: Coruja.falar() tem tom grave, Pardal.falar() tem tom agudo).

## Concorrência

### Animações Simultâneas:

  Usar doTogether no Alice para executar ações concorrentes (ex: Chip corre e os pardais voam ao mesmo tempo).

  Implementar threads para eventos independentes (ex: crescimento da árvore enquanto animais celebram).

## Persistência de Estado do Objeto

### Manutenção de Estado:
  Salvar estados relevantes entre cenas (exemplo: energia do Chip persiste após a cena 4).

  Usar variáveis globais ou classes de controle para armazenar estados (ex: sementePlantada: boolean).

## Complexidade

### Gerenciamento de Complexidade:
  Dividir animações complexas em subprocedimentos (ex: executarSubidaPenhasco() com métodos auxiliares).

  Usar comentários e documentação interna para explicar lógicas intricadas.

## Conclusão 

Este planejamento assegura que a animação não apenas conte uma história, mas também sirva como exemplo didático para os conceitos de Orientação a Objetos. 