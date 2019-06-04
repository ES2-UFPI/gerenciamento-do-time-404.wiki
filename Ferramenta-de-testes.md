
# pyteste

O pytest será a framework que iremos utilizar para realizar os testes nós códigos do projeto. 

### Instalação

Para baixa-lo basta entrar com o seguinte código no prompt:

    pip install -U pytest
Em seguida verifique se tudo foi instalado corretamente:

    $ pytest --version
Você devera visualizar algo como isto:

    This is pytest version 4.x.y, imported from $PYTHON_PREFIX/lib/python3.6/site-packages/pytest.py
    
### Criando um teste
Vamos fazer um teste exemplo. Primeiro, criamos um método que recebe 2 parâmetros e retornar o produto. Em seguida, criamos o método de teste da multiplicação.

    def mult(x,y):
        return x *y
    
    def test_answer():
        assert mult(3,5) == 14
Salve o arquivo e no prompt digite:

    pytest "caminho_para_arquivo/nome_do_arquivo"

Você devera visualizar algo como isto:

    ================================================= test session starts =================================================
    platform win32 -- Python 3.7.3, pytest-4.5.0, py-1.8.0, pluggy-0.12.0
    rootdir: C:\Users\adail
    collected 1 item
    
    mult.py F                                                                                                        [100%]
    
    ====================================================== FAILURES =======================================================
    _____________________________________________________ test_answer _____________________________________________________
    
        def test_answer():
    >       assert mult(3,5) == 14
    E       assert 15 == 14
    E        +  where 15 = mult(3, 5)
    
    mult.py:6: AssertionError
    ============================================== 1 failed in 0.20 seconds ===================

Perceba que ele retornou um erro pois esperávamos que a função retornasse o valor 14 ao invés de 15.

### Executando vários testes

Você pode executar múltiplos testes de só vez. Para fazer isso, os arquivos que contém os testes precisar ser nomeados assim `test_"nome_do_arquivo".py` ou dessa forma `test_"nome_do_arquivo".py`. Então execute o `pytest` sem especificar o arquivo e ele irá procurar todos os arquivos nomeados nesse padrão na pasta atual e todas as subpastas.

### Agrupando os testes em uma única classe
Se você precisa escrever vários testes, talvez você queira que eles fiquem todos em um mesmo aquivo. Observe o exemplo abaixo:

    class TestClass(object):
        def test_one(self):
            x = "this"
            assert 'h' in x
    
        def test_two(self):
            x = "hello"
            assert hasattr(x, 'check')
O pytest irá executar todos os métodos que contém o prefixo `"test_"` no seu nome.
No prompt de comndo digite `pytest -q test_class.py` você deverá visualizar algo parecido com isto.

    ================================= FAILURES =================================
    ____________________________ TestClass.test_two ____________________________
    
    self = <test_class.TestClass object at 0xdeadbeef>
    
     def test_two(self):
     x = "hello"
    >       assert hasattr(x, 'check')
    E       AssertionError: assert False
    E        +  where False = hasattr('hello', 'check')
    
    test_class.py:8: AssertionError
    1 failed, 1 passed in 0.12 seconds
O primeiro teste é executado com sucesso, pois a string "this" possui o carácter "h". Já o segundo falha pois não há um atributo chamado "check" na classe String em python.

No caso, você precisa importar as classes que você desejar testar passando-os como parâmetro para os métodos de teste.

# django - unittest
O Django disponibiliza uma framework baseada na biblioteca unittest padrão do Python. Essa framework adiciona métodos de API e ferramentas que ajudam no teste de ambientes web e no comportamento especifico do Django.

Para escrever um teste será necessário derivas umas das classes bases de teste e então escrever os métodos que realizam o teste para saber se as funcionalidades implementadas funcionam como esperado. Os testes usam o método `asserts`, semelhantes ao descrito no tópico anterior. Quando um teste inicia a sua execução, a estrutura executa os métodos de testes escolhidos em sua classes derivadas. Os métodos de testes são executados de forma independente, com configuração comum ou com comportamento "tear-down" definido na classe, como no exemplo abaixo:
```
class YourTestClass(TestCase):
    def setUp(self):
        # configura o testes antes de cada método ser executado.
        pass

    def tearDown(self):
        # ordena a execução após cada metodo de teste.
        pass

    def test_something_that_will_pass(self):
        self.assertFalse(False)

    def test_something_that_will_fail(self):
        self.assertTrue(False)
```
A classe base mais utilizada para execução dos testes é a `django.test.TestCase`. Ela cria um Database a parte antes de executar qualquer teste e roda cada método de teste é uma transação própria. Além de possuir um teste de Cliente que pode ser usado para simular um interação do usuário.

### Visão geral da estrutura

O Django usa a descoberta de teste integrada do módulo unittest, que descobrirá os testes no diretório de trabalho atual em qualquer arquivo nomeado com o teste padrão * .py, semelhante ao pytest. Você pode criar um módulo próprio, dentro de cada aplicação do projeto, para o código de teste e tenha arquivos separados para os models, views e forms.

### Criando um teste

Vamos montar um teste simples para um suposto model.
Crie um arquivo "test_model.py" dentro do modulo de testes. Abra o arquivo e importe a classe de teste base:
```
from django.test import TestCase
```
Adicione a classe teste abaixo no final do arquivo. Ela demonstra como criar um caso de teste derivando de `TestCase`.

```
class YourTestClass(TestCase):
    @classmethod
    def setUpTestData(cls):
        print("setUpTestData: Run once to set up non-modified data for all class methods.")
        pass

    def setUp(self):
        print("setUp: Run once for every test method to setup clean data.")
        pass

    def test_false_is_false(self):
        print("Method: test_false_is_false.")
        self.assertFalse(False)

    def test_false_is_true(self):
        print("Method: test_false_is_true.")
        self.assertTrue(False)

    def test_one_plus_one_equals_two(self):
        print("Method: test_one_plus_one_equals_two.")
        self.assertEqual(1 + 1, 2)
```




