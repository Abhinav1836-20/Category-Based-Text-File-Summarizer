# Category-Based-Text-File-Summarizer
The project implements a multi-format Text/File Summarizer that can handle PDF, Word, Excel, and plain text files seamlessly.It intelligently extracts text using format-specific logic, ensuring accuracy regardless of document structure or type. This makes the system highly versatile and suitable for real-world use cases involving diverse document inputs.The overall system demonstrates strong integration of NLP models, file-processing logic, category validation, and UI/UX design. It shows practical knowledge of handling real-world document types and applying machine learning models effectively. Because of its modular design, the project can be further enhanced with topic detection, multi-language support, or advanced AI classification.




It uses the powerful Facebook BART-Large-CNN transformer model, which generates concise and meaningful summaries from long or complex content. The model is pre-trained on large datasets, enabling it to produce human-like, context-aware summaries. This ensures consistent performance across different kinds of information, from narratives to technical text.




The system includes mandatory category selection where users must specify a domain such as IT, Health, Finance, Education, Sports, General Knowledge, or Other. It validates the content against predefined keyword lists to check if the text belongs to the selected category. If the content does not match, the system prevents incorrect summarization and alerts the user with a clear contextual message.




The category validation ensures that domain-specific summaries remain meaningful and relevant to the chosen topic. It prevents users from accidentally placing unrelated content under the wrong category, maintaining the logical integrity of the summarization output. This improves accuracy and makes the application suitable for academic or organizational environments requiring domain consistency.




The project also supports combined inputs, meaning users can upload a file and type additional text, merging both sources into one unified summary. This allows users to enhance or extend file content with extra information before summarizing. The system intelligently processes both inputs without conflicts, ensuring smooth multi-source integration.The project also supports combined inputs, meaning users can upload a file and type additional text, merging both sources into one unified summary. This allows users to enhance or extend file content with extra information before summarizing. The system intelligently processes both inputs without conflicts, ensuring smooth multi-source integration.




The project is implemented using Gradio, providing an interactive web-based interface that requires no technical expertise from the user. The interface is simple, intuitive, and visually clean, allowing users to select categories, upload files, and obtain summaries with minimal effort. This makes the application accessible for students, professionals, and general users alike.




