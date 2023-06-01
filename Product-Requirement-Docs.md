## Product Requirements Document (PRD): DataDex

### Feature: SmartScreenshot

Description: The SmartScreenshot feature allows users to capture a screenshot of a web page, such as a news article, and draw a highlighter on the important parts of that screenshot.

#### Requirements:

- Enable users to capture a screenshot of the entire web page or a specific portion.
- Provide a drawing tool that allows users to highlight or annotate the screenshot with shapes, lines, and text.
- Offer options to customize the color, thickness, and style of the highlighter.
- Support undo and redo functionalities for editing the highlights.
- Display the final image with the highlighted portions visible.
- Provide options to copy the final image to the clipboard or save it as a PNG file.
- Should have an automatic mode where it automatically identifies the best angle and viewport and adds highlights without manual editing.

### Feature: DataExtractor

Description: The DataExtractor feature extracts data from the current web page and organizes it in a more presentable format, making it useful for content creators.

#### Requirements:

- Identify and extract relevant data from the web page, such as text, tables, or images.
- Provide an intuitive user interface for viewing and organizing the extracted data.
- Allow users to rearrange the extracted data elements for better presentation.
- Offer formatting options to enhance the appearance of the extracted data, such as font styles, colors, and alignment.
- Support exporting the organized data in a preferred format, such as HTML, Markdown, or zip file, for easy integration into their content creation flow.

### Feature: Content Snippet Library

Description: The Content Snippet Library feature allows content creators to save and organize snippets of text, quotes, or information from web pages into a centralized library. It offers functionalities for highlighting and saving snippets with additional details, as well as the ability to export the entire data into various formats preferred by content creators.

#### Requirements:

- Enable users to highlight text or quotes on a web page by selecting the desired content.
- Provide a user-friendly interface for highlighting that allows users to identify and capture the selected text easily.
- Allow users to save highlighted snippets to the Content Snippet Library.
- Capture the selected text, along with the source URL, timestamp, and any additional metadata.
- Provide options for categorizing and tagging snippets for better organization and easy retrieval.
- Allow users to create custom categories or tags and assign them to each saved snippet.
- Implement a search functionality within the Content Snippet Library to quickly locate specific snippets based on keywords, categories, tags, or other criteria.
- Enable users to apply filters to refine the displayed snippets according to various attributes such as date, source, or relevance.
- Allow users to add annotations or personal notes to each saved snippet for additional context or reminders.
- Provide a text input field or editor to facilitate easy annotation and note-taking.
- Offer the ability to export the entire Content Snippet Library or selected snippets into various formats such as Google Sheets, Notion, or other preferred formats.
- Provide seamless integration with the chosen export formats to ensure smooth data transfer and compatibility.

### Feature: Research Aggregator

Description: The Automatic Research Aggregation feature in DataDex enables users to gather useful data based on the given context from the current web page. By utilizing web crawling techniques, the feature automatically explores multiple links and keywords to create an aggregated content hierarchy related to the topic the user is researching.

#### Requirements:

- Provide a user interface within the DataDex extension for users to select parameters for research aggregation.
- Parameters can include the depth of web crawling, specific websites to include or exclude, preferred content types (e.g., articles, blog posts), and other filtering options.
- Implement web crawling functionality to explore relevant links and websites based on the selected parameters.
* Utilize web scraping techniques to extract content from web pages, including text, images, and other media assets.
* Create an aggregated content hierarchy that organizes the gathered data based on relevance and hierarchy.
* Apply algorithms to group similar content together and present it in a structured manner.
* Design a visual interface to present the aggregated content hierarchy, allowing users to navigate through the collected information easily.
* Provide options for expanding or collapsing sections of the hierarchy and viewing detailed information as needed.
* Enable users to filter and sort the aggregated content hierarchy based on criteria such as date, source credibility, or relevance.
* Offer the ability to export the aggregated content hierarchy in various formats, such as HTML, PDF, or Markdown, for further analysis or integration into content creation platforms.
* Provide seamless integration with popular note-taking or project management tools to enable easy transfer of aggregated research data.