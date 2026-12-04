
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Currículo - Enrico João Pereira</title>

<style>
:root {
    --navy: #123b66;
    --blue: #1f5f9d;
    --mid-blue: #347fbd;
    --pale-blue: #eaf3fb;
    --ink: #263747;
    --muted: #5c7083;
    --line: #cbddec;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 32px 16px;
    background: #e5eef7;
    color: var(--ink);
    font-family: Arial, Helvetica, sans-serif;
    line-height: 1.55;
}

.resume {
    width: min(850px, 100%);
    margin: 0 auto;
    background: white;
    box-shadow: 0 12px 38px rgba(18,59,102,.16);
    border-radius: 8px;
    overflow: hidden;
}

/* CABEÇALHO */

header {
    padding: 42px 58px 34px;
    color: white;
    background: linear-gradient(120deg, var(--navy), var(--blue));
}

h1 {
    margin: 0 0 23px;
    font-size: 34px;
    letter-spacing: .8px;
    text-transform: uppercase;
}

.contact {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 13px 28px;
}

.contact-item {
    min-width: 0;
    padding-left: 13px;
    border-left: 3px solid #8fc5f0;
}

.contact-label {
    display: block;
    color: #c7e3fa;
    font-size: 11px;
    font-weight: bold;
    letter-spacing: 1px;
    text-transform: uppercase;
}

.contact-value {
    display: block;
    color: white;
    font-size: 14px;
    overflow-wrap: anywhere;
}

/* CONTEÚDO */

main {
    padding: 12px 58px 48px;
}

section {
    margin-top: 27px;
    padding-bottom: 22px;
    border-bottom: 1px solid var(--line);
}

section:last-child {
    border-bottom: none;
}

h2 {
    display: flex;
    align-items: center;
    gap: 10px;
    margin: 0 0 13px;
    color: var(--blue);
    font-size: 17px;
    letter-spacing: .8px;
    text-transform: uppercase;
}

h2::before {
    content: "";
    width: 5px;
    height: 19px;
    border-radius: 3px;
    background: var(--mid-blue);
}

p {
    margin: 0;
}

/* OBJETIVO */

.objective {
    padding: 15px 18px;
    background: var(--pale-blue);
    border-left: 3px solid var(--mid-blue);
    border-radius: 0 5px 5px 0;
}

/* FORMAÇÃO */

.entry {
    margin-bottom: 16px;
}

.entry:last-child {
    margin-bottom: 0;
}

.entry strong {
    display: block;
    color: var(--navy);
    font-size: 15px;
}

.entry span {
    display: block;
    margin-top: 2px;
    color: var(--muted);
    font-size: 14px;
}

/* QUALIFICAÇÕES */

.awards p {
    margin-bottom: 10px;
    padding: 9px 13px;
    color: var(--navy);
    background: var(--pale-blue);
    border-radius: 5px;
}

/* IDIOMAS */

.languages {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
}

.language {
    min-width: 150px;
    padding: 10px 14px;
    background: var(--pale-blue);
    border-radius: 5px;
    font-size: 14px;
}

.language b {
    color: var(--navy);
}

/* RESPONSIVIDADE */

@media (max-width: 600px) {
    body {
        padding: 0;
        background: white;
    }

    .resume {
        border-radius: 0;
        box-shadow: none;
    }

    header {
        padding: 34px 25px 28px;
    }

    main {
        padding: 8px 25px 36px;
    }

    .contact {
        grid-template-columns: 1fr;
    }
}

/* IMPRESSÃO */

@media print {
    @page {
        size: A4;
        margin: 0;
    }

    body {
        padding: 0;
        background: white;
    }

    .resume {
        width: 210mm;
        min-height: 297mm;
        border-radius: 0;
        box-shadow: none;
    }

    header {
        padding: 18mm 20mm 12mm;
    }

    main {
        padding: 5mm 20mm 18mm;
    }
}
</style>
</head>

<body>

<div class="resume">

<header>
    <h1>Enrico João Pereira</h1>

    <div class="contact">

        <div class="contact-item">
            <span class="contact-label">Endereço</span>
            <span class="contact-value">
                Rua Rio de Janeiro, Centro, 26
            </span>
        </div>

        <div class="contact-item">
            <span class="contact-label">Telefone</span>
            <span class="contact-value">
                47 99218-3103
            </span>
        </div>

        <div class="contact-item">
            <span class="contact-label">E-mail</span>
            <span class="contact-value">
                enrico.pereira1709@gmail.com
            </span>
        </div>

    </div>
</header>

<main>

<section>
    <h2>Objetivo profissional</h2>

    <p class="objective">
        Buscar uma oportunidade na área de automação,
        aplicar e ampliar meus conhecimentos em programação
        e lógica, adquirir experiência profissional e
        desenvolver minha carreira, mantendo o objetivo de
        concluir uma faculdade e alcançar estabilidade financeira.
    </p>
</section>

<section class="awards">
    <h2>Qualificações e ganhos</h2>

    <p>17 OBMEP - Medalha de Bronze Regional</p>

    <p>17 OBMEP - Medalha de Bronze Nacional</p>
</section>

<section>
    <h2>Formação acadêmica</h2>

    <div class="entry">
        <strong>
            Auxiliar em Programação e Lógica - 01/25 a 12/25
        </strong>
        <span>SENAI TIMBÒ</span>
    </div>

    <div class="entry">
        <strong>Ensino Fundamental - 2017 a 2025</strong>
        <span>Servino Mengarda - Giovani Trentini</span>
    </div>

    <div class="entry">
        <strong>Ensino Médio (Cursando) - 2025 a 2028</strong>
        <span>Giovani Trentini</span>
    </div>
</section>

<section>
    <h2>Idiomas</h2>

    <div class="languages">
        <p class="language">
            <b>Português</b> - Nativo
        </p>

        <p class="language">
            <b>Inglês</b> - Básico
        </p>
    </div>
</section>

</main>
</div>

</body>
</html>
