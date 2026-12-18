from PIL import Image

img = Image.open('input_file_5.png')
print("input_file_5 size:", img.size, img.mode)
img.save('hero.png', format='PNG', optimize=True)

readme_content = """<p align="center">
  <img src="./hero.png" width="100%" alt="Harshal Bane - IT Engineering Student, Builder & Problem Solver" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=720&lines=Hi+there%2C+I'm+Harshal+%F0%9F%91%8B;B.E.+IT+%40+TCET%2C+Mumbai;Building+with+AI%2C+Web3+%26+Full-Stack;Turning+ideas+into+working+software+%F0%9F%9A%80" alt="Typing animation" />
  </a>
</p>

---

## 🧊 About Me

<table>
  <tr>
    <td width="58%" valign="top">

```java
public class Harshal {
    String name       = "Harshal Uttam Bane";
    String degree     = "B.E. Information Technology";
    String college    = "TCET, Mumbai";

    String[] focus    = {
        "AI / LLM Systems",
        "Full-Stack & Mobile Apps",
        "Blockchain & Web3",
        "DSA in Java"
    };

    String motto() {
        return "Code it. Break it. Fix it. Ship it.";
    }
}
