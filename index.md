---
layout: home
use-site-title: true
title: Brand Group
subtitle: Sexual selection and biodiversity
css: "/css/home.css"
---

<section class="home-hero">
  <div class="home-wrap">
    <p class="home-eyebrow">Brand Group &middot; University of Basel</p>
    <h1>Sexual selection and biodiversity</h1>
    <p class="home-lead">Using free-living flatworms as model systems, we study why some lineages diversify while others do not, and how sexual selection contributes to speciation.</p>
    <p class="home-actions">
      <a class="home-btn home-btn-primary" href="#research">Our research</a>
      <a class="home-btn home-btn-ghost" href="/join">Join us</a>
    </p>
  </div>
</section>

<section class="home-section" id="research">
  <div class="home-wrap">

    <article class="theme" id="radiation">
      <figure class="theme-media">
        <img src="/img/home/radiation_map.jpg" alt="Map of the African Great Lakes region with satellite close-ups of sampling sites, next to a phylogenetic tree of Macrostomum species showing the Tanganyika clade, each species' mating syndrome and habitat">
        <figcaption>Sampling sites and phylogeny of <i>Macrostomum</i> in the African Great Lakes.</figcaption>
      </figure>
      <div class="theme-body">
        <h3><i>Macrostomum</i> radiation in East Africa</h3>
        <p>Adaptive radiations, in which a lineage rapidly diversifies into species that occupy a wide range of habitats and show diverse morphological adaptations, are a key driver of biodiversity. However, it remains hard to predict which lineages will radiate, since ecological opportunity alone is not sufficient and many close relatives of radiating lineages do not diversify.</p>
        <p>The cichlid fishes of Lake Tanganyika, Lake Malawi and Lake Victoria are among the best-studied adaptive radiations, while other taxa that have diversified in these lakes have received much less attention. During my PhD research we found evidence for a radiation of <i>Macrostomum</i> flatworms in the region, offering an opportunity to test whether the insights gained from cichlids can be generalised. We investigate the extent and drivers of this radiation, with a particular focus on how intrinsic factors, such as mating behaviour, and extrinsic environmental factors contribute to speciation. We collaborate with the <a href="http://www.salzburgerlab.org">Salzburger Lab</a> for field work in Zambia and Tanzania.</p>
      </div>
    </article>

    <article class="theme theme-flip" id="meiofauna">
      <figure class="theme-media">
        <img src="/img/meiofauna_ecology_isanga.jpeg" alt="Sandy lake shore at Isanga with a person collecting samples in the shallow water">
      </figure>
      <div class="theme-body">
        <h3>Meiofauna ecology</h3>
        <p>Meiofaunal organisms, the microscopic animals that live in the spaces between sediment grains, are important components of aquatic sediment ecosystems. Despite their importance, we know very little about their ecology, including their position in the food web, how they are adapted to a life in sediment, and how much gene flow occurs between populations.</p>
        <p>We study these questions in <i>Macrostomum</i>, combining high-throughput fluorescent imaging based morphometrics with stable isotope analysis, and using population genetic approaches to determine the population structure of species across their range. Taken together, this work will yield insights into the ecology of microscopic animals more broadly.</p>
      </div>
    </article>

    <article class="theme" id="genomics">
      <figure class="theme-media">
        <img src="/img/ncomm_fig4.png" alt="Ribbon plot connecting chromosomes of four Schmidtea planarian genomes, showing extensive rearrangement of gene order between species">
        <figcaption>Chromosome rearrangements between <i>Schmidtea</i> planarian genomes (Ivanković et al. 2024).</figcaption>
      </figure>
      <div class="theme-body">
        <h3>Comparative genomics of flatworms</h3>
        <p>Flatworm genomes are remarkably dynamic. In free-living flatworms, the ancestral arrangement of genes on chromosomes, which is conserved across distantly related animals, has been largely lost, and genomes appear to be continuously reshuffled by chromosomal rearrangements. This makes flatworms an interesting system to study how genome structure evolves and how it interacts with the evolution of gene regulation.</p>
      </div>
    </article>
  </div>
</section>

<section class="home-section home-model">
  <div class="home-wrap home-model-grid">
    <figure class="home-model-media">
      <img src="/img/home/macrostomum_labelled.jpg" alt="Micrograph and labelled drawing of a Macrostomum flatworm showing brain, eyes, pharynx, gut, testes, ovaries, developing eggs and the copulatory stylet">
    </figure>
    <div>
      <h2 class="home-section-title">Why <i>Macrostomum</i>?</h2>
      <ul class="home-facts">
        <li><strong>Global distribution.</strong> <i>Macrostomum</i> flatworms are small aquatic animals with a global distribution. They occur in diverse habitats primarily in the spaces between sand grains, attached to aquatic vegetation, or even in wet moss.</li>
        <li><strong>Transparent.</strong> The worms are small (1-2mm) and highly transparent, allowing us to easily study their internal organs <i>in vivo</i>.</li>
        <li><strong>Reproductive diversity.</strong> <i>Macrostomum</i> are incredibly diverse in terms of reproductive morphology making them ideal models to study the importance of sexual selection.</li>
        <li><strong>Genetic resources.</strong> There are extensive genetic resources for the genus, with transcriptomes available for &gt;100 species and several species with high-quality genome assemblies. Functional genetic investigations via RNA interference and genome editing are established and are routine.</li>
      </ul>
    </div>
  </div>
</section>

<section class="home-section">
  <div class="home-wrap">
    <h2 class="home-section-title">Latest news</h2>
    <div class="home-news">
      {% for post in site.posts limit:3 %}
      <a class="home-news-item" href="{{ post.url | prepend: site.baseurl }}">
        <span class="home-news-date">{{ post.date | date: "%B %-d, %Y" }}</span>
        <span class="home-news-title">{{ post.title }}</span>
        <span class="home-news-excerpt">{{ post.excerpt | strip_html | truncatewords: 25 }}</span>
      </a>
      {% endfor %}
    </div>
    <p class="home-more"><a href="/news">All news&nbsp;&rarr;</a></p>
  </div>
</section>
