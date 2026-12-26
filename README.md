<h1>Zero-Shot Multimodal Event Spotting in Soccer Broadcasts</h1>

<p>
  This repository contains the codebase for the paper
  <strong>
    <a href="https://arxiv.org/abs/2610.37583">
      Zero-Shot Multimodal Event Spotting in Soccer Broadcasts
    </a>
  </strong>
  by Sadia Kamal, Mahmudul Hasan, and Tony Braskich.
</p>

<p>
  Accepted to the main conference of the
  <strong>IEEE International Symposium on Multimedia (ISM 2026)</strong>.
</p>

<h2>Overview</h2>

<p>
  This paper investigates zero-shot soccer event spotting in full-length
  broadcasts using general-purpose multimodal models, without soccer-specific
  parameter fine-tuning.
</p>

<p>
  The framework divides each match into overlapping clips and represents
  each clip using a sparse visual storyboard and an aligned commentary
  transcript. The model identifies events, assigns categories, and predicts
  their temporal locations. Overlapping predictions are then consolidated
  to reduce duplicate detections.
</p>

<p>
  The paper also examines model families, visual input representations, and
  prompt optimization. An evidence-grounded excitement-scoring stage ranks
  detected events and provides natural-language explanations to support
  highlight selection.
</p>

<h2>Dataset and Event Categories</h2>

<p>
  The evaluation uses <strong>three manually annotated soccer broadcasts</strong>
  with <strong>130 ground-truth events</strong> across six categories:
</p>

<ul>
  <li>Goal</li>
  <li>Shot</li>
  <li>Miss</li>
  <li>Corner</li>
  <li>Kickoff</li>
  <li>Yellow card</li>
</ul>

<p>
  Annotations mark event categories and their temporal intervals on the
  original broadcast timeline.
</p>

<h2>Repository Contents</h2>

<pre><code>.
├── README.md
├── video_urls.docx
├── annotations/
│   ├── betis_vs_barcelona.xlsx
│   ├── city_vs_liverpool.xlsx
│   └── city_vs_united.xlsx
└── results/
    └── event_taxonomy.csv
</code></pre>

<ul>
  <li>
    <strong><code>video_urls.docx</code>:</strong>
    Source links for the evaluated broadcasts.
  </li>
  <li>
    <strong><code>annotations/</code>:</strong>
    Manually created temporal annotations, with one spreadsheet per match.
  </li>
  <li>
    <strong><code>results/event_taxonomy.csv</code>:</strong>
    The event categories used in the evaluation.
  </li>
</ul>

<h2>Videos</h2>

<p>
  The original soccer broadcasts are <strong>not redistributed</strong>
  in this repository. Refer to <code>video_urls.docx</code> for the public
  source links. Video availability is controlled by the hosting platform and
  content owners.
</p>

<h2>Evaluation</h2>

<p>
  Predicted event timestamps are compared with manually annotated intervals.
  A prediction is a true positive when it matches an event of the same
  category within the interval or the specified temporal tolerance. Each
  prediction and ground-truth event can be matched at most once. The default
  tolerance is <strong>±5 seconds</strong>.
</p>

<p>
  Predictions are consolidated before event-level evaluation to reduce
  duplicate detections from overlapping clips.
</p>

<p>
  The paper reports event-level precision, recall, F1, mean average precision,
  and temporal localization error. On the three-match evaluation, the best
  configuration achieved <strong>72.0% F1@5s</strong> and outperformed the
  SoccerNet-trained CALF and NetVLAD++ baselines in a cross-dataset setting.
  The storyboard representation reduced inference cost by
  <strong>72%</strong> compared with individual-frame input in the reported
  comparison.
</p>

<p>
  These results are based on three broadcasts. The supervised baselines were
  evaluated through cross-dataset transfer, so differences in annotation
  conventions and broadcast characteristics may affect comparisons. See the
  <a href="https://arxiv.org/abs/2610.37583">paper</a> for the complete
  protocol, experimental settings, and results.
</p>

<h2>Citation</h2>

<p>If you use these resources, please cite the arXiv version:</p>

<pre><code>@misc{kamal2026zeroshot,
  title         = {Zero-Shot Multimodal Event Spotting in Soccer Broadcasts},
  author        = {Kamal, Sadia and Hasan, Mahmudul and Braskich, Tony},
  year          = {2026},
  eprint        = {2610.37583},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  doi           = {10.48550/arXiv.2610.37583},
  url           = {https://arxiv.org/abs/2610.37583}
}
</code></pre>

<h2>Data Usage</h2>

<p>
  The annotations and metadata are provided for research and reproducibility
  purposes. Copyright in the linked soccer broadcasts remains with the
  respective content owners; this repository does not redistribute or claim
  ownership of the original videos.
</p>

<p>
  Users are responsible for complying with the source platforms' terms and
  applicable rights when accessing the broadcasts.
</p>
