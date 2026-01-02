# Projeto AJAX - Consulta de CEP

Projeto desenvolvido como prática do curso **Fullstack Java da EBAC**, com foco em comunicação entre front-end e back-end utilizando AJAX.

## 📋 Sobre o Projeto

Este projeto é uma aplicação web simples que demonstra o uso de requisições AJAX para buscar informações de endereço através do CEP utilizando a API ViaCEP. O projeto aborda diferentes métodos de fazer requisições assíncronas em JavaScript.

### Funcionalidades

- Busca de endereço completo através do CEP
- Máscara automática para formatação do CEP (00000-000)
- Indicador visual de carregamento durante a requisição
- Preenchimento automático dos campos de endereço

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura da página
- **Bootstrap 4.6.2** - Framework CSS para estilização
- **Bootstrap Icons** - Ícones da interface
- **jQuery** - Biblioteca JavaScript
- **jQuery Mask Plugin** - Plugin para máscaras de input
- **ViaCEP API** - API pública para consulta de CEPs

## 📚 Conceitos Estudados

O projeto demonstra três formas diferentes de fazer requisições AJAX:

### 1. XMLHttpRequest (Código comentado)
```javascript
const xhttp = new XMLHttpRequest();
xhttp.open('GET', endpoint);
xhttp.send();
```

### 2. jQuery AJAX (Código comentado)
```javascript
$.ajax(endpoint).done(function(resposta){
    // Processamento da resposta
})
```

### 3. Fetch API (Implementação atual)
```javascript
fetch(endpoint)
    .then(response => response.json())
    .then(data => {
        // Processamento dos dados
    })
```

> **Nota:** O código contém exemplos comentados que foram utilizados como demonstração pelo professor durante as aulas, mostrando a evolução das técnicas de requisições assíncronas.

## 🚀 Como Executar

1. Clone este repositório ou faça o download dos arquivos

2. Abra o arquivo `frete.html` em seu navegador

3. Digite um CEP válido no campo (formato: 00000-000)

4. Clique no botão de busca (ícone de lupa)

5. O endereço será preenchido automaticamente

## 📁 Estrutura do Projeto

```
AJAX/
│
├── frete.html           # Página HTML principal
├── main.js              # Lógica JavaScript e requisições AJAX
├── jquery.js            # Biblioteca jQuery
├── jquery.mask.min.js   # Plugin de máscara para inputs
├── .gitignore           # Arquivos ignorados pelo Git
└── README.md            # Documentação do projeto
```

## 🎓 Curso

**Curso:** Fullstack Java - EBAC (Escola Britânica de Artes Criativas e Tecnologia)

**Módulo:** Comunicação Front-end com Back-end

**Objetivo:** Aprender e praticar requisições AJAX utilizando diferentes abordagens (XMLHttpRequest, jQuery AJAX e Fetch API)

## 📝 API Utilizada

- **ViaCEP:** [https://viacep.com.br/](https://viacep.com.br/)
  - Endpoint: `https://viacep.com.br/ws/{cep}/json/`
  - Método: GET
  - Retorno: JSON com dados do endereço

## 🔍 Exemplo de Uso

1. Insira um CEP válido (ex: 01310-100)
2. Clique no botão de busca
3. O sistema buscará o endereço na API ViaCEP
4. O campo de endereço será preenchido com: Logradouro, Bairro - Cidade - UF

## 📌 Observações

- O projeto utiliza CDNs para Bootstrap e Bootstrap Icons
- Os arquivos jQuery estão incluídos localmente no projeto
- O código contém exemplos didáticos comentados para fins de aprendizado
- A aplicação requer conexão com a internet para acessar a API ViaCEP

## 👨‍💻 Desenvolvedor

Desenvolvido por Gilberto de Paiva Melo como parte dos estudos do curso Fullstack Java da EBAC.

---

⭐ Projeto educacional - EBAC 2026
