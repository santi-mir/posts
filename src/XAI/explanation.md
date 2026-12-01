# Explanation

This post is an introduction to explanations.

--------------

## What is an explanation?

<!-- They are more than the presentation of causes, though that is an essential aspect.  -->

In [Studies in The Logic of Explanation][logic_of_expl_hempel], Hempel and Oppenheim (1948) give one definition of _explanation_:

<!-- I cut off this text to make it brief, but they compare it to a "mere description". -->
> To explain the phenomena in the world of our experience, to answer the question "why?" rather than only the question "what?", is one of the foremost objectives of rational enquiry (...)

[How People Explain Action (...)][autonomous_intelligent_systems] (Malle et. al., 2017) emphasises the social interaction involved in explanations:

> Explanation is arguably a three-value predicate: someone, a communicator, explains something to someone, an audience.

More recently, in the book "Why we ask why?" (2026), Tania Lombrozo defines _explanation_ in similar terms to Hempel and Oppenheim's[^lomb_hemp] (using italics as the original quote does):

> _Explanations are responses to actual or implied why- or how-questions that offer understanding about what's being explained_.

[Explanation in artificial intelligence: insights from the social sciences][explanations_social] (2019), Miller proposes that explanation is both a process and a product.[^miller_from_lombrozo]

Inspired by those views, we specify the process of explaining as:

1. There is a phenomenon to explain (explanandum),
2. Hypotheses are generated and selected (cognitive process),
3. Hypotheses and descriptions are communicated to an audience (social process).

All or some of the above steps may repeat; for example, by refining the explanandum and re-evaluating the hypotheses. Eventually, one "best" explanation or hypothesis is _selected_ until it is either:

- Contradicted by experience (falsified),
- Superseded by a simpler or more general one,
- Shown to be inconsistent with prior knowledge,
    <!-- - False consequences, -->
    <!-- - Fails to explain other cases, -->
- Other reasons.

The _product_ view, on the other hand, is the resulting or distilled version of this process.

--------------

<details>

<summary>Scientific Explanation (optional section, click or tap to open)</summary>

Scientific explanation is a type of explanation, so it inherits all the characteristics mentioned earlier.

What makes it _scientific_ is a complex topic. On the whole, scientific explanations tend to be general, supported by large bodies of knowledge (including theories and laws), and the hypotheses (usually) need to be testable (falsifiable).

This paper on the [duality of predictive models][bajorath] describes what constitutes _scientific understanding_ of a phenomenon (references removed) as:

> (...) if there is an underlying intelligible theory such that scientists can qualitatively comprehend the consequences of this theory without the need for quantitative analysis and exact calculations.

</details>

--------------

Let's now dive into the first of the two process involved in an explanation.

## The Cognitive Process

<!-- The first part of the process of explaining is the cognitive process. -->

In the earlier definition by Lombrozo, a word stands out: _understanding_. She adds:

> For an explanation to successfully generate understanding, its recipient has to do some work to connect the dots between the explanation and what's being explained.

And then includes an important characteristic:

> This is what we demand of explanations: that they give us understanding by identifying what differentiates what we are trying to explain (...) from some contrastive alternative (...)

In summary, the cognitive process aims to produce _understanding_ by "connecting the dots" or generating hypotheses against a contrasting case (which can be implicit).[^causal]

Let's now expand on contrastive questions and explanations.

### Alternative Outcomes (Contrastive Questions)

[Miller et. al.][beware_inmates_asylum] state that assigning causes is "_necessary to provide explanations_"[^attribution].

And rather than _complete_ causal chains, humans tend to _select_ or prioritise some causes over others. Choosing a reference case can help with this task, as [Hesslow][causal_selection_problem] argues:

> What I want to suggest, then, is that the explanandum should be construed as a relation which involves three things: an _object a_, an _object of comparison b_ and an _explanandum property E_ which a has and b does not have.

The book "Why we ask why?" states a similar idea:

> This is what we demand of explanations: that they give us understanding by identifying what differentiates what we are trying to explain (...) from some contrastive alternative (...)

And also [Miller et. al.][beware_inmates_asylum]:

> Perhaps the most important result from this work is that explanations are _contrastive_; or more accurately, _why–questions_ are contrastive. That is, _why–questions_ are of the form "_Why P rather than Q?_", where _P_ is the _fact_ that requires explanation, and _Q_ is some _foil_ case that was expected.

In the case of "Why P?" questions there is usually an _implicit_ foil; Miller gives an example of this case:

> (...) "Why did Mr. Jones open the window?" with the response "Because he was hot" is not useful if the implied foil is Mr. Jones turning on the air conditioner, as this explains both the fact and the foil; or if the implied foil was why Ms. Smith, who was sitting closer to the window, did not open it instead, as the cited cause does not refer to a cause of Ms. Smith's lack of action.

In summary, comparison is a way to subtract similarities and focus on the differences, which ideally will be explanatory. This is why explanations are considered _contrastive_.

We can aggregate these concepts into a diagram:

```mermaid
flowchart TB
subgraph "Why Y1 rather than Y2?"
A["P1,Q,R,..."]-->B["Y1"]
C["P2,Q,R,..."]-->D["Y2"]
end

subgraph "Why Y1?"
X["P,Q,R,..."]-->Y["Y1"]
end
```

As a hypothetical example consider "Y1 = It snows." when P = P1 and "Y2 = It rains." when P = P2. So we ask: Why did it snow rather than rain? Because P's value was P1 (had it been P2 it would have rained instead).

>[!IMPORTANT]
> By cancelling causes leading to both outcomes (or similarities) and focusing on the differences, contrasts simplify explanation generation.

#### The case of "Not A"

When we ask "_Why did it rain today?_", then assuming the foil "not rain" isn't very helpful. We would be inspecting all the causes leading to "rain".

If instead we ask _Why did it rain rather than hail?_ then at least many necessary causes are shared, and don't need consideration (only the differences do).

#### Causal Graphs

<!-- Aspects of graphs: root simplicity (n root nodes), node breadth (n connections of a node)... -->

The graph shown earlier is a simple causal graph, a topic which will soon be expanded (not in this post).

We have mentioned that understading is related to "connecting the dots", "hypothesis generation" and philosophers usually take it as _how things hang together_ or how they are related.[^mu]

Most of these ideas of _understanding_ can be seen as variations on the more formal idea of a causal graph (or just graphs when they aren't causal such as under classification).

Or less confidently, the building of the graphs seems (one way) to get understanding, and what allows us to predict and reuse our gained understanding.

<!-- Causes far in a causal graph usually require so we need more "dots", until the relationship becomes mechanistically clear.) -->

#### The challenge that remains

However, selecting a useful reference case (or foil), one that isolates the relevant causes, is far from trivial. As [Explaining Explanations in AI][xxai] states:

> However, choosing a relevant set of cases or events against which contrastive explanations are provided is not a straightforward challenge. (...)

Often multiple foils may be proposed, leading to different explanations.

--------------

<details>
<summary>Aside on Counterfactuals (optional section, click or tap to open)</summary>

### The Idea of Counterfactuals

<!-- We have considered that causes are necessary for explanations, and how foils can help us answer  -->
<!-- When asking "Why P rather than Q?" the foil is a counterfactual,  -->

_Counterfactual_ is a general term that means _contrary to the facts_.

Counterfactuals _aren't restricted to_ causal inference (c.f. ["Counterfactual Explanations"](#alternative-sources-and-outcomes-counterfactual-explanations)), but they _can be used to_ define causes, as we do next.

Consider two events: A and B. Consider also that, had A not happened first, B wouldn't have happened next. We conclude that A is the cause of B (via a counterfactual view of causes).

This definition doesn't imply we must know _how_ A leads to B. It is a _cause_ if it solves the counterfactual.

_How do counterfactuals relate to contrastive explanations?_ They relate in two ways:

1. Because the _foil_ itself is a counterfactual,
2. Because we are inferring a cause; that is, an answer to our question would imply the counterfactual "Had X (the cause) not happened P wouldn't have happened but Q would."

We have argued that the cognitive process (of an explanation) often involves (and benefits from) using contrastive questions such as: "Why P rather than Q?". Contrastive questions aim to spotlight some event that leads to P and to "not Q".

Next, we will continue to explore contrastive explanations but change the question slightly.

</details>

--------------

### Alternative Sources (What if ...?)

What-if questions (or Alternative Sources) ask what would be the outcome _after changing_ the initial state; the unknown is the effect or outcome.

They ask: "What would happen with the outcome if we change the input (or source)?"

It may involve changing an existing cause, or appending a new one. For example: What if we add water to the lit fire?

Visually:

```mermaid
flowchart TB
subgraph "What if X' rather than X?"
X-->Y
X'["X'"]-->Z["?"]
end
```

### Alternative Sources and Outcomes (Counterfactual Explanations)

[Counterfactual explanations without opening the black box (...)][counterfactual_explanations_gdpr] defines "Counterfactual Explanations" as:

> We define Counterfactual Explanations as statements taking the form: Score p was returned because variables V had values (v1, v2,...) associated with them. If V instead had values (v1', v2',...), and all other variables had remained constant, score p' would have been returned.
>
> While many such explanations are possible, an ideal counterfactual explanation would alter values as little as possible and represent a closest world under which score p' is returned instead of p. The notion of a "closest possible world" is thus implicit in our definition.

So instead of the question "_Why P rather than Q?_" we ask "_What minimal changes (to the inputs) take us from P to P' (or Q)?_".
<!-- But we can't know in advance which metric to use.-->

```mermaid
flowchart TB
subgraph "Smallest X to X' shift to change Y to Y'?"
subgraph W[Initial]
direction LR
X-->Y
end
subgraph Q["Changes To"]
direction LR
X'["~X"]-->Z["Y'"]
end
W --> Q
end
```

Another kind of counterfactual seeks for the output to remain the same rather than to change (for fairness purposes), they state:

> Kusner et al.58 consider counterfactuals where the subject belongs to a different race or sex, and require that the decision made remain the same under such a counterfactual for it to be considered fair. In contrast, we consider counterfactuals in which the decision differs from its current state.

This one could be called **Alternative Sources Equal Outcome**.

```mermaid
flowchart TB
subgraph "Change X to X' expect same Y"
X-->Y
X' --> Y
end
```

## Summary of the Views

1. **Why-questions** (Relate to Alternative Outcomes) ask for the source that _led to_ the current state (and may use a reference state or contrast); the unknown is the cause (or source),
2. **What-if questions** (Alternative Sources) ask for the outcome _after changing_ the initial state; the unknown is the effect (or outcome),
3. **Counterfactual Explanations** (Alternative Sources and Outcomes, next section): asks for the smallest change to X (~X) leading not to Y but to Y'; the unknown is the necessary change in X.

<!-- ### All Diagrams -->
<!---->
<!-- ```mermaid -->
<!-- flowchart TB -->
<!-- subgraph "Why Y rather than Y'?" -->
<!-- A["P1,Q,R,..."]->B["Y"] -->
<!-- C["P2,Q,R,..."]->D["Y'"] -->
<!-- end -->
<!-- subgraph "What if X' rathen than X?" -->
<!-- X->Y -->
<!-- X'["X'"]->Z["?"] -->
<!-- end -->
<!---->
<!-- subgraph "Smallest change in X to change Y to Y'?" -->
<!-- subgraph W[Initial] -->
<!-- direction LR -->
<!-- L["X"]->M["Y"] -->
<!-- end -->
<!-- subgraph Q["Changes To"] -->
<!-- direction LR -->
<!-- L'["~X"]->M'["Y'"] -->
<!-- end -->
<!-- W -> Q -->
<!-- end -->
<!-- ``` -->

--------------

<details>
<summary>Is causal attribution necessary for explanations? (optional, tap or click to open)</summary>

<!-- Unless the model embodies a causal graph based on the real world inferring from the model's behaviour a cause in the real world would be incorrect. And even if it does model the causal structure of the world, we still need to test the inference. -->

--------------

Let's consider a few explananda (and focus on the last two):

- Actions of a character in a story,
- Human actions and events in the physical world rather than simulated.
- An output of a digital simulation based off a causal graph,
    - We can do causal inference, as a hypothesis to be tested (or trusted).
- An output of a digital simulation not based off a causal graph,
    - e.g. correlation models, here we can't make inferences about the causal structure of the world, but we can certainly make inferences about the model and about the world, such as with counterfactual explanations.

We can also make the digital model itself an object of explanation (explanandum), and besides Counterfactual Explanations we can ask why (or whether) the model learnt something, about its internal structures or even the etiology of the model (e.g. what data it has been trained on).

For "human actions and events" this isn't simple either, for example:

- Human actions may be based on an explanatory framework such as the character of a person and theory of mind (attributes that are hard to point at in narrower ways),
- Human actions and events may be based on a mechanical framework and causes,
- Or even within some other framework.

There are also in-between examples such as classifying an object: "Why are spiders arthropods rather than insects?" The answer isn't a causal mechanism, but we can make a counterfactual with it, the question is clear and can be answered. So in this case I would argue that not all explanations require causal attribution.

<!-- In my current view, this means that it's best to consider explanations independently of a notion of physical cause. Rather, explanations provide _understanding_ in responses to why questions (explicit or implicit), and usually use a contrast. -->
<!---->
<!-- But the notion of cause may be not totally aligned with _explanations_ unless we explicitly include one. -->

The problem can become quite complex. In most cases though, we will be able to tell what is going on, and the strategies described here will still generally apply.

<!-- (we can consider even more cases), in fact her group published ["Machine Understanding"][mu] considering _understanding_ in different views. So, would the meaning fo a word explained by its evolution in time be considered an explanation? I would say so. -->

</details>

--------------

<!-- Pearl has a "Ladder of Causation" for causal attribution (assigning causes): -->
<!---->
<!-- 1. Association / correlation: can't assign causes, -->
<!-- 2. Interventions: experiments where $X$ is a cause if  $P(Y | do(X_i)) \gt P (Y)$ (other variables remain constant) i.e. $X$ increases the probability of the outcome; also observations in double blind, randomised controlled trials (RCTs), -->
<!-- 3. Cause-finding Counterfactuals: require that we have a causal graph. -->

## Social Process (Communication)

We have gone through the _cognitive process_ and how contrastive questions (and related questions) can aid the generation and selection of a hypotheses or causes (real or virtual).

The second process is that of communication. This isn't just the _transfer of knowledge_; in the best cases, it involves an exchange between the participants (explainer and explainee), as in a e.g. dialogue.

The communication can be aided by the [gricean maxims][gricean_maxims]: rules of _effective_ communication.

- **Informative** (Quantity): right amount of context and details,
- **Truthful** (Quality, or Fidelity): the explanation should be true,
- **Relevance** (Relation): avoid presumed-known or superfluous details, focus on what provides insight,
    - One example given earlier is to focus on unexpected events, whilst ignoring what is presumed to be known by the listener.
- **Manner** (clarity): express it in elegant terms.

In some cases, humans also tend to prefer concrete over abstract explanations, so "concreteness" could be added to the list.

_Relevance_ is primarily related to the _causal selection problem_ in relation to an audience, as [Malle et. al., state][autonomous_intelligent_systems]:

> How do people solve this problem? They determine what exact question the audience is interested in (McClure and Hilton 1998); they take into account what their audience member already knows (Slugoski et al. 1993); and they offer elements of explanations that build bridges between presumed knowledge and novel information (Korman and Malle 2016). In short, they offer explanations that generate coherence in a knowledge structure of old and new information (Thagard 1989).

_Contrastive explanations_ can also take care of many of these aspects automatically, by selecting a contrast that is relevant or understood by the audience.

## What was left out

Our starting point was _causal hypotheses_ and then expanded towards _virtual causes_ and the _classification_ of items.

Some explanations don't use hypotheses; for example, the answer to how a task is performed or how to get somewhere.

These cases could be included in a broader definition of explanations.

The book "Why we ask why?" by Lombrozo (2026) states (with bold emphasis) that "**Explanations are mental acts, not just facts**". And it is worth mentioning some aspects influencing the mental act:

- A person's initial state of knowledge and beliefs,
- What the goals and stakes are,
- How exhaustive the search is,
- And so forth.

Many of these aspects were not discussed, but are still interesting and real.

<!-- This below _is_ described -->
<!-- - How the explanandum is constructed or defined, such as _in contrast to what_ it is explained; -->

--------------

<details>
<summary>Sources</summary>

1. [Studies in the logic of explanation][logic_of_expl_hempel] (1948), Their _logically deductive_ model, and the related _covariation_ model (Kelley, 1967) isn't how human explanations are considered in social and cognitive sciences any more. However, these are important historical background.
1. [Explanations, Predictions and Laws][scriven] (1948),
1. [On the mechanization of abductive logic][abductive_logic] (1973). The first page is quite interesting.
1. [The Problem of Causal Selection][causal_selection_problem] (1988) fascinating and easy-to-read article.
1. [Explainable AI: Beware of Inmates Running the Asylum Or: How I Learnt to Stop Worrying and Love the Social and Behavioural Sciences][beware_inmates_asylum] (2017): Section 1 describes what the wrong approach is: building explanation models with an idea of explanation that only applies to experts. Section 2 surveys papers and notes almost none uses insights from social science of explanation to build their XAI algorithms, and even less evaluate them on humans. Section 3 is the most useful, and describes **which insights from social sciences could be used** (and points to research).
   - And an extension of that work ["Explanation in artificial intelligence: insights from the social sciences"][explanations_social] (2019, 38 pages).
   - Once the why-cause is found (diagnosis), it may be communicated, making rules of conversation relevant: [Gricean Maxims of Communication][gricean_maxims] (blog-post), or [Wikipedia's][wikipedia_gricean].
   - The definition of explanation extends previous work by Lombrozo on [The structure and function of explanations][lombrozo] (2006).
1. [How People Explain Action (and Autonomous Intelligent Systems Should Too)][autonomous_intelligent_systems] (2017). Argues that Agents will necessarily have initiative, planning, decision making and people will regard them as intentional agents. They will explain them (and expect the system to do so) as if it were a human.
1. [Explaining Explanations in AI][xxai] (2019), a fantastic paper, from the perspective of "explanation sciences" (philosophy, cognitive sciences, social sciences). Defines terms clearly (XAI, Explanation in XAI, Interpretability/Explainability), distinguishes the main areas (transparency and post-hoc interpretability), and names important post-hoc methods.
1. [Counterfactual explanations without opening the black box: Automated decisions and the GDPR][counterfactual_explanations_gdpr] (2019) defines counterfactual explanations pretty clearly.
1. Blog Posts: [What is Explainable AI?][what_is_xai] (2022) and from [IBM][xai_ibm].
1. [Good Explanations in Explainable Artificial Intelligence (XAI): Evidence from Human Explanatory Reasoning][byrne_human_explanations] (2023). This paper discusses certain aspects of human explanations and understanding. For example: the illusion of understanding, thinking fast (intuitive, heuristic) and slow (deliberate, methodical), and explanatory stances. It also discusses counterfactual and causal explanations.

</details>

<!-- Also, a very interesting experiment in terms of explainability was <https://distill.pub>. -->

[abductive_logic]:https://www.ijcai.org/Proceedings/73/Papers/017.pdf

[autonomous_intelligent_systems]: https://aaai.org/papers/16009-16009-how-people-explain-action-and-autonomous-intelligent-systems-should-too/

[bajorath]: https://www.cell.com/cell-reports-physical-science/fulltext/S2666-3864(25)00115-8

[beware_inmates_asylum]: http://arxiv.org/abs/1712.00547

[byrne_human_explanations]: https://doi.org/10.24963/ijcai.2023/733

[causal_selection_problem]: https://www.researchgate.net/publication/232592695_The_problem_of_causal_selection

[counterfactual_explanations_gdpr]: https://heinonline.org/hol-cgi-bin/get_pdf.cgi?handle=hein.journals/hjlt31&section=29c

[explanations_social]: https://doi.org/10.1016/j.artint.2018.07.007

[gricean_maxims]: https://effectiviology.com/principles-of-effective-communication/

[logic_of_expl_hempel]: https://fitelson.org/woodward/hempel_oppenheim.pdf

[lombrozo]: https://fitelson.org/few/few_08/lombrozo_reading.pdf

[mu]: https://www.cell.com/trends/cognitive-sciences/fulltext/S1364-6613(26)00077-X

[scriven]: https://fitelson.org/woodward/scriven_epl.pdf

<!-- [XAI for whom]: http://arxiv.org/abs/2106.05568 -->
[wikipedia_gricean]: https://en.wikipedia.org/wiki/Cooperative_principle

[what_is_xai]: https://www.sei.cmu.edu/blog/what-is-explainable-ai/

[xai_ibm]: https://www.sei.cmu.edu/blog/what-is-explainable-ai/

[xxai]: https://dl.acm.org/doi/10.1145/3287560.3287574

[^lomb_hemp]: Their definitions are similar, but their conceptions are quite different. As a brief idea, Hempel considers that we are assigning phenomena to general laws, and then deducing it, or predicting a new case.
[^miller_from_lombrozo]: From Lombrozo's work.
[^causal]: Here I am avoiding to say "causal hypotheses". For example, the section on "virtual causes" and classification argues that those involve explanations without physical causes. They are "causes" in the sense they can determine an output of a model, but will only be correlations (to the real world case) unless they are based on a physical causal graph.
[^attribution]: Attribution theory is about how people assign causes to events.
[^mu]: An interesting overview of philosphical views on understanding, including a pluralist framerowk of understanding, and what counts as evidence of it, is given in [Machine Understanding][mu] (Lombrozo et. al., 2026).

<!-- -->
<!---->
<!-- > In short, contrastive theories argue that causal explanations inevitably involve appeal to a counterfactual case, be it a cause or event, which did not occur. A canonical example is provided by Lipton Lipton (1990): "To explain why P rather than Q, we must cite a causal difference between P and not-Q, consisting of a cause of P and the absence of a corresponding event in the history of not-Q". -->

<!-- Also, not all causal explanations involve counterfactuals.[^funny] -->

<!-- _Why-questions_ asking for a cause (causal explanation) can be answered via causal-counterfactual explanations. -->
<!-- Counterfactual explanations don't use a hypothesised causal graph, so they aren't causal explanations (don't do causal attribution). In their own words: -->

<!-- At the same time, this means that counterfactual explanations (that I called "alternative sources and outcomes") can be used to assign "virtual causes" rather than real, unless the model represents the real world via a causal graph. -->

<!-- And this is because machine learning models are usually doing correlation, which is very useful for prediction. To do causal inference the model must be representing a causal graph that exists in the real world. -->
<!-- "virtual causes", which are responsible for the output of a model (e.g. when we change the input and changes the output, or not causes when they don't), and real causes, related to virtual or actual causal models of the world. -->

<!-- The paper on the [duality of models][bajorath] touches on this aspect, and how framing a model within a scientific framework (in particular causal theories), can be useful. -->

<!-- classifies some of the selection criteria such as: proximal over distal events, abnormal or unexpected events over expected ones, and so forth. He then states (bold added): -->

<!-- > Many of the selection criteria listed in Section 3 can be construed as the result of **choosing different objects of comparison or reference classes**. Let us consider again the fire in the barn, and let us suppose that we have in the back of our minds the picture of a normal barn. (...) the normal barn has not caught fire, it follows that an explanatorily relevant condition for this barn's catching fire must be abnormal. Thus, selection of **abnormal conditions** can be viewed as the result of comparing the explanandum object with a normal object. -->
<!---->
<!-- And continues: -->
<!---->
<!-- > (...) the difference between this barn now and this barn yesterday, i.e. we would be selecting a **precipitating** cause [proximal in the list above]. Selection of the **unexpected** may be viewed as the result of explaining the difference between an expected and an actual outcome. (...) -->
<!---->
<!-- Here is another illustration by Hesslow: -->
<!---->
<!-- > For instance, if we want to explain why the fly Ml has shorter wings than Nl, then the temperature in which the flies were raised is explanatorily irrelevant, since the temperature was the same in both cases. The mutated gene on the other hand was present in one case and absent in the other. It is, therefore, explanatorily relevant. -->
