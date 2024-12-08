# Project Workflow Instructions

## I. Subpage Teams and Branch Management
- Will each subpage have a pod team? a.k.a few people to work on the pages: Abstract, Intro, Challenges, etc.? If so, it’s important you discuss who will create a new branch for each, check Section I.  
- IMPORTANT TO be aware who edits what or who is responsible for what so we avoid overwriting each other’s code or making a mess.  
- REMEMBER THIS FIRST ALWAYS:  
  - So, first, one of you in your pod team will add an edit to your assigned files in our main branch:  

### BUT
- When committing your first change a.k.a. SAVING your first update of our code, choose the second longer one that says  
  “Create a new branch for this commit and start a pull request.”  
- Notice that I changed the “anaricamaemendoza-patch-1” to a more specific name:  
  “anaricamaemendoza-abstract-styling” or it could just be “anaricamaemendoza-abstract-html”  
- Our format could be “yourname-file” meaning the file you created branches for or “yourname-feature” where feature is the task you’re working on.  

### Again
- When you create a clone branch instead of directly committing/saving to our main branch, you won’t overwrite the existing styles that we already have (the stuff I did last night). It’s important we have a copy of the main working one before we merge new codes.  
- You don’t need to create a new branch for every small action, but it’s good practice to create one for specific pages, subpages, or tasks. For example, if you’re styling the "Challenges" section or adding content to "Case Studies," make a branch like challenges-styling or case-studies-update. This keeps changes organized and prevents conflicts with others working on the project.  
- You will see at the pull request stage that you’ll be able to specify which pre-existing branch to save your changes to. (don’t choose main)  

- Use clear branch names so everyone knows what they’re for, and only work on one feature or section per branch.  
- GitHub will guide you to create a pull request for this first edit (see screenshot above)  

### In the pull request:
- Add a title that briefly describes your work.  
  Example: "Styled abstract section and added CSS improvements"  
- Write a description summarizing the changes you made.  
  Example: "Added a new abstract-cards class to style the abstract section with padding, borders, and background color. Also fixed margin inconsistencies."  

### OKAY
- So what if you have to make another change? Do you have to edit the main branch files and click again “Create a new branch for this commit and start a pull request.” when saving????  
  NO, you don’t. Do NOT edit or save changes that way the second time around because you already “Created a branch” in your first edit earlier. Instead, you will revisit the newly created branch and commit the changes in that same new branch.  
- Go to the Code tab in GitHub, and click on the branch dropdown to see a list of all existing branches.  
- If the branch you did from your first request already exists, select it instead of creating a new one every commit. Because if you select “create a new branch” again and type in the name of that existing branch you did, it will add -1 at the name, making this a new branch, which risks you won’t see the changes well on your end.  

- As you switch from the main branch to your branch, you will see the same files. This is normal because branches share the base structure of the repository (the files and folders). However, what you see in each branch might differ depending on what has been edited or committed to that branch.  
- Now that you’re on your new branch, you should commit all changes in that branch.  

---

## TO ENSURE
- Your work is okay or that you can verify that it works before you submit a pull request (of merging your work to our main branch), you can view the live version of your work through the ff:  

### Use GitHub Pages for Live Preview:
- What we will do is switch to your branch and view the link. Steps:  
  1. Go to Settings > Pages.  
  2. Deploy your branch. (Instead of the main branch, switch it to the branch you just created.)  
  3. Use the link GitHub generates to preview their work live.  
  See my example above:  

---

### Check our progress of our deployed main branch here:  
- [Group K Main Branch Live Preview](https://mms-142-group-k-2024.github.io/mms142-groupk-2024/)  

---

## INSTRUCTION FOR ALL SUBPAGES:
- I think it’s good that there are references or clickable links/hyperlinked texts for references?  
- Use clickable, hyperlinked text for references where applicable inside a paragraph. Example:  

```html
<p>Agriculture has been facing numerous challenges in recent years, including climate change and resource scarcity. <a href="https://example.com">Click here to read more</a> about how these factors are impacting global food production.</p>

```markdown
```

---

## Page-Specific Instructions

### **FOR ABSTRACT/HOME PAGE (`index.html`)**
- Replace the placeholder content of Abstract in HTML. Up to you if you want to add any more styling but I find the home page good enough because it has our decorative title image. But if you have any more ideas, feel free to do so.  
- The first most important thing is to replace the content.  
  1. Locate the `<p>` tags containing the "lorem ipsum" text in the HTML file.  
  2. Replace the placeholder text with the finalized introduction.  
- For different styling of elements, create your own class or ID to avoid affecting the existing styles in the CSS.  
- Using a specific class allows all elements with that class to share the same styling.  
  - Example:  
    ```html
    <p class="abstract-cards"> This is a long-winded paragraph with a styled box around it. </p>
    ```
  - Then define the class in CSS and commit changes using the instructions above.

---

### **FOR INTRODUCTION PAGE (`about.html`)**
- Replace the placeholder paragraph.  
- If someone has ideas for the styling of the page (since the current layout is just a block of text), feel free to update it.  
- Replace the placeholder "lorem ipsum" text inside the `<p>` tags with finalized content.  
- For styling elements, create unique classes or IDs to avoid affecting other CSS styles.

---

### **FOR CHALLENGES IN AGRI (`challenges.html`)**
- The layout and styling for this section are complete.  
- Replace placeholder images in the `/images` folder with real images. Ensure:
  - The file names are descriptive (e.g., `tractor-icon.png` or `farmer-icon.png`).  
  - SVG icons are styled via CSS if necessary.  
  - Update `<img>` tags to ensure proper alt attributes and linking.  
- Add a button below the content:  
  ```html
  <a href="solutions.html" class="button">AgriTech as a Solution</a>
  ```

---

### **FOR SOLUTIONS IN AGRICULTURE (`solutions.html`)**
- Decide whether references should be added here or on a new "References" subpage.  
- Revamp this page as needed.  
- Add a button linking to `case-studies.html`:
  ```html
  <a href="case-studies.html" class="button">View Case Studies</a>
  ```

---

### **FOR CASE STUDIES (`case-studies.html`)**
- Update placeholders with finalized images and content for KITA and MAYANI.  
- Add hyperlinks where applicable (e.g., inside dropdowns).  
- Consider enhancing dropdown content to include more detailed explanations.  
- Revise the summary at the end of the page to include references or additional insights.

---

### **FOR CONCLUSIONS (`conclusion.html`)**
- Replace placeholder content with finalized text.  
- Improve the styling for lists and paragraphs (e.g., add unique classes).  
- Collaborate with team members proficient in CSS or use AI for guidance.

---

### **FOR OUR TEAM (`team.html`)**
- Replace "role" descriptions with accurate information.  
- Add team images, preferably using the same images as in MyPortal.  
- Rename images to include full names (e.g., `john-doe.jpg`). Ensure proper linking in the HTML.

---

## Important Reminders
- **Preview Before Proposing Changes:**  
  Use GitHub Pages or a deployment tool like Netlify or Vercel for live previews.  
  - Steps:
    1. Go to the repository settings and enable GitHub Pages.
    2. Deploy the branch you’re working on.
    3. Use the live link to verify your work.
- **Understand Pull Request Context:**  
  - Pull requests don’t make changes live automatically—they’re requests to merge updates into a branch.  
  - Always review and test before merging.  

### Why This Matters:
- Live previews help verify functionality and appearance.
- Share demos with teammates or reviewers.
- Catch and fix issues before merging to the main branch.
```
