<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sanjeev's Portfolio</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-weight/6.4.0/css/all.min.css">
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; }
        header { display: flex; justify-content: space-between; align-items: center; padding: 20px; background-color: #333; color: white; }
        .logo { font-size: 24px; font-weight: bold; }
        nav a { color: white; text-decoration: none; margin-left: 20px; font-weight: 500; }
        section { padding: 40px 20px; border-bottom: 1px solid #ddd; }
        .skills-container { display: flex; gap: 30px; margin-top: 20px; }
        .skill-box { text-align: center; font-size: 18px; }
        .skill-box i { font-size: 40px; display: block; margin-bottom: 10px; color: #007acc; }
    </style>
</head>
<body>

    <header>
        <div class="logo">Sanjeev</div> 
        <nav>
            <a href="#about">About Me</a>
            <a href="#projects">Project Details</a>
            <a href="#skills">Skills</a>
            <a href="#recommendations">Recommendations</a>
        </nav>
    </header>

    <section id="about">
        <h2>About Me</h2>
        <p>Hello! I am Sanjeev, an MCA student passionate about web development, software engineering, and building responsive, user-friendly applications.</p>
    </section>

    <section id="projects">
        <h2>Project Details</h2>
        <p>Details about my recent academic and personal development projects will go here.</p>
    </section>

    <section id="skills">
        <h2>Skills</h2>
        <div class="skills-container">
            <div class="skill-box">
                <i class="fab fa-html5" style="color: #E34F26;"></i>
                <span>HTML5</span>
            </div>
            <div class="skill-box">
                <i class="fab fa-css3-alt" style="color: #1572B6;"></i>
                <span>CSS3</span>
            </div>
            <div class="skill-box">
                <i class="fab fa-js-square" style="color: #F7DF1E;"></i>
                <span>JavaScript</span>
            </div>
            <div class="skill-box">
                <i class="fab fa-bootstrap" style="color: #7952B3;"></i>
                <span>Bootstrap</span>
            </div>
            <div class="skill-box">
                <i class="fab fa-java" style="color: #007396;"></i>
                <span>Java</span>
            </div>
        </div>
    </section>

    <section id="recommendations">
        <h2>Recommendations</h2>
        <p>Endorsements and peer recommendations from colleagues and mentors.</p>
    </section>

</body>
</html>
