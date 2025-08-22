const personagens = [
    {
        nome: "Steve Rogers",
        codinome: "Capitão America",
        armaPrincipal: "Escudo americano",
        armaSecundaria: "",
        velocidade: 75,
        forca: 75,
        resistencia: 80,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },


 {
        nome: "Tony Stark",
        codinome: "Homem de Ferro",
        armaPrincipal: "Armadura",
        armaSecundaria: "",
        velocidade: 90,
        forca: 84,
        resistencia: 82,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

    {
        nome: "Bruce Banner",
        codinome: "Hulk",
        armaPrincipal: "Força bruta",
        armaSecundaria: "",
        velocidade: 73,
        forca: 100,
        resistencia: 96,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

   

    {
        nome: "Natasha Romanoff",
        codinome: "Viúva Negra",
        armaPrincipal: "Armas de fogo",
        armaSecundaria: "Habilidades de espionagem",
        velocidade: 70,
        forca: 80,
        resistencia: 71,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

    {
        nome: "Thor filho de Odin",
        codinome: "Thor",
        armaPrincipal: "Martelo Mjolnir",
        armaSecundaria: "",
        velocidade: 81,
        forca: 90,
        resistencia: 92,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

    {
        nome: "Peter Parker",
        codinome: "Homem Aranha",
        armaPrincipal: "Teia",
        armaSecundaria: "Sentido aranha",
        velocidade: 93,
        forca: 85,
        resistencia: 80,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

    {
        nome: "Stephen Vincent Strange",
        codinome: "Doutor Estranho",
        armaPrincipal: "Olho de Agamotto",
        armaSecundaria: "Manto da Levitação",
        velocidade: 100,
        forca: 90,
        resistencia: 90,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },

{
        nome: "Thanos",
        codinome: "Thanos",
        armaPrincipal: "Manopla do infinito",
        armaSecundaria: "",
        velocidade: 72,
        forca: 100,
        resistencia: 100,
        descricao: function () {
            return "Nome do personagem: " + this.nome + "\n"
                + "Codinome do personagem: " + this.codinome + "\n"
                + "Arma secundaria: " + this.armaSecundaria + "\n"
                + "Velocidade: " + this.velocidade + "\n"
                + "Força: " + this.forca + "\n"
                + "Resistência: " + this.resistencia;
        }
    },
    
];

function compararPersonagens(p1,p2){
    console.log(p1.descricao());
    console.log("VS");
    console.log(p2.descricao());

    const atributos = ["velocidade", "forca", "resistencia"];
    if (p1.velocidade > p2.velocidade) {
        console.log(p1.codinome+" é mais rapido que "+p2.codinome);
    } else if (p2.velocidade > p1.velocidade) {
        console.log(p2.codinome+" é mais rapido que "+p1.codinome);
    } else {
        console.log("Ambos tem a mesma velocidade");
    }


    if (p1.forca > p2.forca) {
        console.log(p1.codinome+" é mais forte que "+p2.codinome);
    } else if (p2.forca > p1.forca) {
        console.log(p2.codinome+" é mais forte que "+p1.codinome);
    } else{
        console.log("Ambos tem a mesma força");
    }


    if (p1.resistencia > p2.resistencia) {
        console.log(p1.codinome+" é mais resistente que "+p2.codinome);
    } else if (p2.resistencia > p1.resistencia){
        console.log(p2.codinome+" é mais resistente que "+p1.codinome);
    }else{
        console.log("Ambos tem a mesma resistencia");
    }
}

for (let t = 0; t < personagens.length; t++) {
    for (let j = t + 1; j < personagens.length; j++) {
        compararPersonagens(personagens[t], personagens[j]);
        console.log("-------------------------------------------");
    }

}
