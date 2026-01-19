# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:** A flex container is the parent element that has Flexbox enabled, while flex items are the direct children inside that container. The flex container controls how its flex items are laid out, aligned, and spaced. You make an element a flex container by applying `display: flex` (or `display: inline-flex`) to it.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:** The main axis is the primary direction flex items are laid out, which is determined by the `flex-direction` property (row or column). The cross axis runs perpendicular to the main axis. `justify-content` aligns items along the main axis, while `align-items` aligns items along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:** Flexbox is best for one-dimensional layouts where items are arranged in a row or a column, such as a navigation bar or a card list. CSS Grid is designed for two-dimensional layouts that control both rows and columns, like an entire page layout with a header, sidebar, main content, and footer. For example, a navbar fits Flexbox, while a dashboard layout fits Grid.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:** The `fr` unit in CSS Grid represents a fraction of the available space in the grid container. It allows columns or rows to scale proportionally. `grid-template-columns: 1fr 2fr 1fr` creates three columns where the middle column is twice as wide as the left and right columns.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:** A media query is a CSS feature that applies styles based on device characteristics like screen width. They are important for responsive web design because they allow layouts to adapt to different screen sizes. Example:

```css
@media (min-width: 768px) {
  body {
    font-size: 18px;
  }
}
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:** Mobile-first design means designing for small screens first and then progressively enhancing the layout for larger screens using media queries. This approach improves performance and usability on mobile devices. It also encourages cleaner layouts and ensures essential content is prioritized before adding complexity for desktops.
