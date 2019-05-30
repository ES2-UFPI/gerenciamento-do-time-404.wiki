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

    def func(x):
        return x + 1
    
    def test_answer():
        assert func(3) == 5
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
