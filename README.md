 Causal Diagnosis of Exoplanet Transit Signals

 What if a brightness dip isn't a planet — can we figure out what actually caused it?

When astronomers look for exoplanets using transit photometry, they search for tiny dips in a star's brightness. The problem is that a dip doesn't automatically mean there's a planet.

An eclipsing binary, light from a nearby star, or even a signal that doesn't really look like a transit can produce something very similar.

Most classification approaches stop at:

Planet / Not Planet

I wanted to go one step further and ask:

If it isn't a planet, what is causing the signal?

So I built a machine-learning pipeline that tries to diagnose the cause of a transit-like signal.
What does the project do?

The system classifies candidates into four categories:

- Planet
- Eclipsing Binary
- Blend Contamination
- Not Transit-Like

The project uses real data from NASA's Kepler and TESS missions, rather than a small synthetic dataset.

The main Kepler dataset contains thousands of real candidate signals from the NASA Exoplanet Archive.

 Why is Blend Contamination interesting?

This ended up being one of the most interesting parts of the project.

A planet and an eclipsing binary can leave fairly recognizable patterns in the light curve. Blend contamination is different.

Imagine you're observing one star, but another nearby star is close enough that its light gets mixed into the same measurement.

The dip you're seeing might actually be coming from the neighboring star.

So the important clue isn't necessarily the shape of the light curve.

It's where the light is coming from.

That led to a hypothesis:

> Maybe blend contamination is difficult to identify because we're trying to detect a spatial problem using mostly photometric features.

I tested this by adding centroid-offset measurements to the model.

And it made a big difference.

Results

 Initial model

I first trained a Random Forest using five physical features:

- Orbital period
- Transit duration
- Transit depth
- Planetary radius
- Host-star temperature

The model reached:

75% overall accuracy

 Class  F1 Score 

 Planet | 0.85 
Eclipsing Binary | 0.78 
 Not Transit-Like | 0.67 
 Blend Contamination | 0.54 

Blend Contamination was clearly the hardest class.

I then trained an XGBoost model using the same data.

It reached 76% accuracy, with a very similar pattern of which classes were easy and difficult.

 Adding centroid information

I then added two centroid-offset measurements.

The result:

| Class | Before | After |

| Planet | 0.85 | 0.95 
| Eclipsing Binary | 0.78 | 0.81 
| Not Transit-Like | 0.67 | 0.74 
| Blend Contamination | 0.54 |0.70 

Overall accuracy increased from:

75% → 84%

The biggest improvement was exactly where the hypothesis predicted:

Blend Contamination: 0.54 → 0.70 F1

The centroid-offset feature also became the most important feature in the model.

I didn't want to rely on just one model

One thing I wanted to avoid was getting a good-looking result from one machine-learning algorithm and assuming it must be correct.

So I built a completely different validation approach using a similarity graph.

Each candidate becomes a node, and candidates that look similar in feature space are connected.

Then I used community detection to see whether naturally occurring groups in the data corresponded to the four physical classes.

The interesting part is that the algorithm didn't use the class labels when building the graph.

Afterwards, I compared the discovered communities with the actual labels.

The Kepler data showed statistically significant structure compared with randomly shuffled labels.

The same general pattern appeared again:

- Planets formed relatively recognizable regions.
- Eclipsing binaries showed strong structure.
- Blend contamination was much more scattered.

After adding centroid information, a community dominated by Blend Contamination appeared for the first time.

This gave an independent piece of evidence supporting what the supervised models were showing.

SHAP: understanding why the model makes a prediction

I also didn't want the model to simply say:

> "Blend Contamination — 78%"

without explaining why.

I used SHAP to look at the features responsible for individual predictions.

For Blend Contamination, the centroid-offset measurements became the dominant factors.

Large centroid offsets pushed the model toward a Blend Contamination diagnosis, while small offsets pushed it away.

So the model's behavior lined up with the physical explanation I was testing.

Testing the idea on TESS

I also wanted to see whether the approach was specific to Kepler.

So I repeated the analysis using TESS data.

TESS doesn't provide the same detailed false-positive labels available in the Kepler dataset, so this part was evaluated as a simpler:

Planet vs False Positive

classification problem.

Results:

| Model | Accuracy |
|---|---:|
| Random Forest | 80% |
| XGBoost | 81% |

The approach transferred reasonably well, although the TESS unsupervised clustering results were less stable than Kepler's.

I kept that limitation in the project rather than hiding it.

 I also built some tools around the model

Instead of stopping after getting an accuracy number, I tried to think about what someone could actually do with the predictions.

1. Candidate triage

The model's confidence can be converted into different review levels.

For the Kepler model:

- High confidence: ≥ 0.80
- Medium: 0.50–0.80
- Low: < 0.50

Candidates with high confidence could be prioritized differently from uncertain candidates.

For example, the high-confidence Kepler tier had 97.3% accuracy.

 2. Similar resolved cases

Given a new candidate, the system finds previously resolved candidates that look similar.

The idea is simple:

> "Has something that looked like this been seen before, and what happened to it?"

This also gives another trust signal through the similarity distance.


