import re
import io

ORIGINAL = """<h1 align="center">Hi 👋, I'm Smit Patel</h1>
<h3 align="center">"4th Year Tech Enthusiast | Exploring New Skills & Building Cool Stuff"</h3>

- 🌱 I’m currently learning **AI**

- 👨‍💻 All of my projects are available at [https://github.com/SmitPatel323](https://github.com/SmitPatel323)

- 💬 Ask me about **ANY OF MY SKILLS**

- 📫 How to reach me **temp25873@gmail.com**

- ⚡ Fun fact "**I overthink, but it fuels my problem-solving!**"

<h3 align="left">Connect with me:</h3>
<p align="left">
<a href="https://x.com/smitpatel114065" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/twitter.svg" alt="https://x.com/smitpatel114065" height="30" width="40" /></a>
<a href="https://linkedin.com/in/smit-patel-370103297/" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="linkedin.com/in/smit-patel-370103297/" height="30" width="40" /></a>
<a href="https://instagram.com/smitpatel_0405" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/instagram.svg" alt="smitpatel_0405" height="30" width="40" /></a>
<a href="https://www.hackerrank.com/profile/smitpatel0405" target="blank"><img align="center" src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/hackerrank.svg" alt="https://www.hackerrank.com/profile/smitpatel0405" height="30" width="40" /></a>
</p>

<h3 align="left">Languages and Tools:</h3>

<p align="left">

<a href="https://getbootstrap.com" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bootstrap/bootstrap-plain-wordmark.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.w3schools.com/css/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.figma.com/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://www.vectorlogo.zone/logos/figma/figma-icon.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.framer.com/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://www.vectorlogo.zone/logos/framer/framer-icon.svg" width="40" height="40"/>
</a>

<br>

<a href="https://git-scm.com/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.w3.org/html/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.java.com" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" width="40" height="40"/>
</a>
<br>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" width="40" height="40"/>
</a>

<br>

<a href="https://www.php.net" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/php/php-original.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.postgresql.org" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.python.org" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.sqlite.org/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://www.vectorlogo.zone/logos/sqlite/sqlite-icon.svg" width="40" height="40"/>
</a>

<br>

<a href="https://tailwindcss.com/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" width="40" height="40"/>
</a>
<br>
<a href="https://dotnet.microsoft.com/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/dot-net/dot-net-original-wordmark.svg" width="40" height="40"/>
</a>
<br>
<a href="https://angular.io" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/angularjs/angularjs-original.svg" width="40" height="40"/>
</a>
<br>
<a href="https://nextjs.org/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nextjs/nextjs-original.svg" width="40" height="40"/>
</a>
<br>
<a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer" style="margin:10px;">
<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="40" height="40"/>
</a>

</p>


<h3 align="left">Support:</h3>
<p><a href="https://www.buymeacoffee.com/smitpatel"> <img align="left" src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="50" width="210" alt="smitpatel" /></a></p><br><br>
"""

PHOTO = """<p align="center">
  <img src="profile.jpg" alt="Smit Patel" width="180" style="border-radius:50%; border:4px solid #f0561d;" />
</p>

"""


# Official page for each skill: opened on click, and the name shows on hover.
SKILL_URLS = {
    "Python": "https://www.python.org",
    "JavaScript": "https://developer.mozilla.org/en-US/docs/Web/JavaScript",
    "Java": "https://www.java.com",
    "PHP": "https://www.php.net",
    "Django": "https://www.djangoproject.com",
    "FastAPI": "https://fastapi.tiangolo.com",
    "React.js": "https://react.dev",
    "Express.js": "https://expressjs.com",
    "Node.js": "https://nodejs.org",
    "Flutter": "https://flutter.dev",
    "React Native (Expo)": "https://expo.dev",
    "PostgreSQL": "https://www.postgresql.org",
    "MySQL": "https://www.mysql.com",
    "SQLite": "https://www.sqlite.org",
    "MongoDB": "https://www.mongodb.com",
    "Firebase (Firestore)": "https://firebase.google.com/docs/firestore",
    "Git": "https://git-scm.com",
    "GitHub": "https://github.com",
    "Postman": "https://www.postman.com",
    "Framer": "https://www.framer.com",
    "Android Studio": "https://developer.android.com/studio",
    "TestFlight": "https://developer.apple.com/testflight/",
    "Google Play Console": "https://play.google.com/console",
    "Twilio": "https://www.twilio.com",
    "Meta WhatsApp Cloud API": "https://developers.facebook.com/docs/whatsapp/cloud-api",
    "REST APIs": "https://restfulapi.net",
}


# Badges below already show their name, so they stay plain (no link, no tooltip).
def badge(label, color, logo=None):
    lab = label.replace(" ", "%20").replace("(", "%28").replace(")", "%29").replace("&", "%26")
    logo_part = f"&logo={logo}&logoColor=white" if logo else ""
    return f'<img src="https://img.shields.io/badge/{lab}-{color}?style=for-the-badge{logo_part}" alt="{label}" />'


# Icon grid in "Languages and Tools" has no visible names, so each icon gets a hover tooltip.
ICON_NAMES = {
    "https://getbootstrap.com": "Bootstrap",
    "https://www.w3schools.com/css/": "CSS",
    "https://www.figma.com/": "Figma",
    "https://www.framer.com/": "Framer",
    "https://git-scm.com/": "Git",
    "https://www.w3.org/html/": "HTML",
    "https://www.java.com": "Java",
    "https://developer.mozilla.org/en-US/docs/Web/JavaScript": "JavaScript",
    "https://www.php.net": "PHP",
    "https://www.postgresql.org": "PostgreSQL",
    "https://www.python.org": "Python",
    "https://www.sqlite.org/": "SQLite",
    "https://tailwindcss.com/": "Tailwind CSS",
    "https://dotnet.microsoft.com/": ".NET",
    "https://angular.io": "Angular",
    "https://nextjs.org/": "Next.js",
    "https://www.typescriptlang.org/": "TypeScript",
}


def add_icon_tooltips(text):
    def fix(m):
        name = ICON_NAMES.get(m.group(1))
        if not name:
            return m.group(0)
        return f'<a href="{m.group(1)}" target="_blank" rel="noreferrer" style="margin:10px;" title="{name}">'
    return re.sub(r'<a href="([^"]+)" target="_blank" rel="noreferrer" style="margin:10px;">', fix, text)


def row(items):
    return "<p>\n  " + "\n  ".join(badge(*i) for i in items) + "\n</p>\n"


# CV skills, added as badges inside the existing "Languages and Tools" block.
SKILL_ROWS = (
    "<br>\n"
    + row([("Python", "3776AB", "python"), ("JavaScript", "F7DF1E", "javascript"),
           ("Java", "ED8B00", "openjdk"), ("PHP", "777BB4", "php")])
    + "<br>\n"
    + row([("Django", "092E20", "django"), ("FastAPI", "009688", "fastapi"),
           ("React.js", "61DAFB", "react"), ("Express.js", "000000", "express"),
           ("Node.js", "339933", "nodedotjs"), ("Flutter", "02569B", "flutter"),
           ("React Native (Expo)", "20232A", "react")])
    + "<br>\n"
    + row([("PostgreSQL", "4169E1", "postgresql"), ("MySQL", "4479A1", "mysql"),
           ("SQLite", "003B57", "sqlite"), ("MongoDB", "47A248", "mongodb"),
           ("Firebase (Firestore)", "FFCA28", "firebase")])
    + "<br>\n"
    + row([("Git", "F05032", "git"), ("GitHub", "181717", "github"), ("Postman", "FF6C37", "postman"),
           ("Framer", "0055FF", "framer"), ("Android Studio", "3DDC84", "androidstudio"),
           ("TestFlight", "0D96F6", "apple"), ("Google Play Console", "34A853", "googleplay")])
    + "<br>\n"
    + row([("Twilio", "F22F46", "twilio"), ("Meta WhatsApp Cloud API", "25D366", "whatsapp"),
           ("REST APIs", "009688", None)])
)

# End of the existing "Languages and Tools" block (right before the Support heading).
END_MARKER = '</p>\n\n\n<h3 align="left">Support:</h3>'
assert ORIGINAL.count(END_MARKER) == 1
result = PHOTO + add_icon_tooltips(ORIGINAL).replace(END_MARKER, SKILL_ROWS + END_MARKER)

with io.open("README.md", "w", encoding="utf-8", newline="\n") as f:
    f.write(result)
print("README.md written:", len(result), "chars")
