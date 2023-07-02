# Unveiling the Enigmatic World of Web Accessibility: Insights from Cyd Stumpel

**Who is Cyd Stumpel?**

Cyd Stumpel, a creative developer, embarked on her journey into the realm of web development during her CMD study in 2014. Despite initial struggles with JavaScript, she persevered and even pursued a minor in web development in 2017, which laid the foundation for her grasp of the "basics." It was during her internship that she truly immersed herself in the world of real-world coding.

Initially, Cyd worked at a company called "Matiz," but in 2020, she ventured into the realm of freelancing. She also dedicates a day or two each week to working for FDND (Frontend Design & Development). Notably, she contributed her talents to Talpa, where she developed a website for Sallali. Cyd's exceptional work caught the attention of Awwwards, where she not only serves as a jury member but also received an award herself for her outstanding portfolio. Awwwards provides a platform where individuals can submit their own work and compete for prestigious website awards.

## The Mystery Behind Inaccessible Award-Winning Websites

Cyd sheds light on the perplexing phenomenon of numerous websites winning awards despite their lack of accessibility. She presents several reasons to explain this discrepancy:

1. Many developers are self-taught and may lack knowledge of accessibility standards.
2. Does this imply that the jury is at fault for not recognizing accessibility issues? The short answer is yes, but the longer answer is more nuanced. Accessibility accounts for only one-sixth of the overall grading criteria, which means that it is not given sufficient weight.

## Key Takeaways from Cyd's Presentation

During her presentation, Cyd demonstrated how the jury evaluates websites, showcasing examples of websites that lacked keyboard accessibility and others that received high grades for responsiveness despite their lack of true responsiveness.

She also highlighted common mistakes found in creative websites, including:

1. Disabling the ability to select text.
2. Removing focus styles without providing suitable replacements.
3. Eliminating native scrolling functionality.
4. Neglecting to provide alternative text for buttons, images, and other elements.
5. Failing to offer text alternatives for letter animations.
6. Not considering the `prefers-reduced-motion` setting.

## The Pitfalls of Bad Defaults

Cyd addresses the curse of bad defaults, citing examples such as removing outlines or using `user-select: none`. These practices hinder accessibility and limit user interactions.

To overcome these challenges, she suggests the following tips:

1. Reconsider default settings, resets, and commonly used code snippets.
2. Incorporate text alternatives for letter, word, and line animations.
3. Consider native functionality when using virtual scrolling libraries.
4. Respect user settings, particularly in regard to animations.

Cyd keeps herself updated by following GreenSock (GSAP) on Twitter and recommends exploring Awwwards for inspiration and insights on what to avoid.

## Live Coding and Insights

During her presentation, Cyd showcased her work and shared her coding process. She utilized GSAP and SplitText to split the text and employed `aria-hidden="true"` to prevent screen readers from reading the split text individually, ensuring a seamless experience. Additionally, she used `add.()"prefers-reduce-motion"` to apply reduced motion settings for users who have enabled it, enhancing accessibility. The `stagger` feature enabled her to control the duration of animations, adding a personalized touch. By organizing each character in separate `span` elements, she could easily utilize the browser's `find` command. It's crucial to apply `split.revert` after the animation to ensure the text is recognized as a whole and not as separate characters.



