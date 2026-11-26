
Despite the rapid growth of context length of large language models (LLMs) , LLMs still perform poorly in long document summarization. An important reason for this is that relevant information about an event is scattered throughout long documents, and the messy narrative order impairs the accurate understanding and utilization of LLMs for long documents. 

To address these issues, proposed novel summary generation framework, called HERA. Specifically, it first segment a long document by its semantic structure and retrieve text segments about the same event, and finally reorder them to form the input context. 

Evaluate this approach on two long document summarization datasets. The experimental results show that HERA outperforms foundation models in ROUGE, BERTScore and faithfulness metrics, while HERA does not require additional fine-tuning and resources.


Article:

The 2024 UEFA Champions League final was held at ==Wembley Stadium== in London, England, ==on 1 June 2024==, between German club Borussia ==Dortmund== and Spanish club ==Real Madrid==. …

For Borussia Dortmund, this was their third UEFA Champions League final appearance, and Real Madrid played in a record-extending 18th European Cup/UEFA Champions League final, and their second in three years. They previously ==won 14 finals== and lost three. …

Real Madrid defeated Dortmund ==2-0==  to become the team with ==the most European Cup/UEFA Champions League titles of all time.== …

Summarises:

On June 1, 2024, Real Madrid defeated Dortmund 2-0 at Wembley Stadium to win a record-extending 15th title.


	<div style="display: flex; align-items: center; gap: 15px; font-family: sans-serif; overflow-x: auto; padding: 20px 0;">

  <!-- Original Document -->
  <div style="display: flex; flex-direction: column; gap: 8px; align-items: center;">
    <div style="text-align: center; font-weight: bold; margin-bottom: 5px; font-size: 0.9em;">Original Document</div>
    <div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 4px; border: 2px dashed #aaa; padding: 8px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">1</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">2</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">3</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">4</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">5</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
  </div>

  <div style="font-size: 1.5em; color: #3498db; font-weight: bold;">➔</div>

  <!-- Segment Bag -->
  <div style="display: flex; flex-direction: column; gap: 8px; align-items: center;">
    <div style="text-align: center; font-weight: bold; margin-bottom: 5px; font-size: 0.9em;">Segment Bag</div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">1</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">3</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #e67e22; padding: 6px; border-radius: 8px; background: #fde8d8;">
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">1</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">5</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">2</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">4</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">3</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">4</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">5</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
    <div style="text-align: center; font-size: 0.75em; color: #666; margin-top: 10px; max-width: 160px; line-height: 1.2;">Generate Summary Sentence as Representation of Paragraph</div>
  </div>

  <div style="font-size: 1.5em; color: #3498db; font-weight: bold;">➔</div>

  <!-- Reordered Paragraph -->
  <div style="display: flex; flex-direction: column; gap: 8px; align-items: center;">
    <div style="text-align: center; font-weight: bold; margin-bottom: 5px; font-size: 0.9em;">Reordered Paragraph</div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">1</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">3</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #e67e22; padding: 6px; border-radius: 8px; background: #fde8d8;">
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">1</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">5</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">2</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">4</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #e67e22; padding: 6px; border-radius: 8px; background: #fde8d8;">
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">4</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">3</div>
      <div style="border: 2px solid #e67e22; background: #fde8d8; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
    </div>
    <div style="display: flex; gap: 4px; border: 2px dashed #aaa; padding: 6px; border-radius: 8px; background: #f9f9f9;">
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">6</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">8</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">5</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">9</div>
      <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 8px; border-radius: 4px; text-align: center; font-weight: bold;">7</div>
    </div>
    <div style="text-align: center; font-size: 0.75em; color: #666; margin-top: 10px; max-width: 160px; line-height: 1.2;">Reorder Paragraphs according to Summary Sentence</div>
  </div>

  <div style="font-size: 1.5em; color: #3498db; font-weight: bold;">➔</div>

  <!-- Overall Summary -->
  <div style="display: flex; flex-direction: column; gap: 8px; align-items: center;">
    <div style="text-align: center; font-weight: bold; margin-bottom: 5px; font-size: 0.9em;">Overall Summary</div>
    <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 15px; border-radius: 4px; text-align: center; font-weight: bold;">S1</div>
    <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 15px; border-radius: 4px; text-align: center; font-weight: bold;">S2</div>
    <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 15px; border-radius: 4px; text-align: center; font-weight: bold;">S3</div>
    <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 15px; border-radius: 4px; text-align: center; font-weight: bold;">S4</div>
    <div style="border: 2px solid #27ae60; background: #d5f5e3; padding: 4px 15px; border-radius: 4px; text-align: center; font-weight: bold;">S5</div>
    <div style="text-align: center; font-size: 0.75em; color: #666; margin-top: 10px; max-width: 160px; line-height: 1.2;">Aggregate Summary of All Events</div>
  </div>

  <div style="font-size: 1.5em; color: #3498db; font-weight: bold;">➔</div>

  <!-- Final Summary -->
  <div style="border: 3px dashed #c0392b; background: #fde8d8; padding: 10px 20px; border-radius: 8px; font-weight: bold; font-size: 1.1em;">Summary</div>
	



Many studies explore the mechanism why the performance of LLMs degrades in long-context scenarios.

propose HERA, a long document summary generation framework via context packaging and reordering. The document is divided into small text segments by paragraph, then we retrieve the segments about the one event and we use LLM to arrange in semantic order to form the input. After that, LLM uses the packed context to generate a summary of the event. 

Finally, the summaries of several important events are combined as the summary of the entire document. The packaged context only retains the content related to the event, preventing LLMs from being misled by irrelevant information, while the reordered context promotes LLMs to understand the information more accurately.

### Approach

#### Context Packaging

HERA divides the original document into a series of text segments by paragraphs, and use a small summarization model to generate sentence-long local summaries for these text segments as their keys for retrieval and reordering. Because LLMs have better information retrieval and ranking capabilities than supervised methods ([Sun et al., 2023](https://arxiv.org/html/2502.00448v1#bib.bib19)), HERA uses an LLM to retrieve paragraphs related to each event in turn. If these partial abstracts are still too long, HERA will split them into several parts for easier retrieval. then selects the top-ranked segments as the relevant paragraphs for that event, combining them into a separate segment bag.

#### Context Reordering

There are many models ([Lai et al., 2021](https://arxiv.org/html/2502.00448v1#bib.bib13); [Zhu et al., 2021](https://arxiv.org/html/2502.00448v1#bib.bib26); [Ghosal et al., 2021](https://arxiv.org/html/2502.00448v1#bib.bib7); [Jia et al., 2023](https://arxiv.org/html/2502.00448v1#bib.bib9)) for sentence ordering, which make the final output logically smooth and clear. Most of models use graph neural networks or Transformers to extract co-occurrence relationships and semantic connections between sentences. HERA uses the current state-of-the-art sentence reordering model NAON ([Bin et al., 2023](https://arxiv.org/html/2502.00448v1#bib.bib1)) to order the paragraphs in the segment bag, and HERA use the summary sentence of each paragraph as their representative to speed up the sorting. Finally, HERA sort the corresponding paragraphs according to the order of the summary sentences. HERA uses LLM to generate summaries for the reordered segment bag and again uses LLM to aggregate these summaries into an overall summary of the original document. Figure [1](https://arxiv.org/html/2502.00448v1#S1.F1 "Figure 1 ‣ 1 Introduction ‣ HERA: Improving Long Document Summarization using Large Language Models with Context Packaging and Reordering") illustrates the process of HERA for generating summaries for long documents.

