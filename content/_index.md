---
# Leave the homepage title empty to use the site title
title: ''
date: 2022-10-24
type: landing

sections:
  - block: about.biography
    id: about
    content:
      title: About me
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
  - block: experience
    content:
      title: Experience
      date_format: Jan 2006
      # Experiences.
      #   Add/remove as many `experience` items below as you like.
      #   Required fields are `title`, `company`, and `date_start`.
      #   Leave `date_end` empty if it's your current employer.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - title: Doctoral Candidate
          company: University of Gothenburg
          company_url: 'https://www.gu.se/en'
          company_logo: lgu
          location: Gothenburg
          date_start: '2023-05-23'
          date_end: ''
          description: |2-
              Responsibilities include:
              * PhD Project: Trade-off Management in MLOps
              * Teaching: Agile Software Project Management
              * Supervision: BSc & MSc Theses  

        - title: Project Manager
          company: SPV
          company_url: 'https://spv.se/en/about-your-pensions/'
          company_logo: lspv
          location: Sundsvall
          date_start: '2021-08-31'
          date_end: '2021-12-01'
          description: |2-
              Responsibilities include:
              * HMR Product Management
              * SCRUM Project Management
              * Frontend Development

        - title: Business Analyst
          company: Naumen
          company_logo: lnaumen
          location: Ekaterinburg
          date_start: '2019-07-01'
          date_end: '2020-08-31'
          description: |2-
              Responsibilities include:
              * ITSM365™ Product Management
              * Business Analysis
              * Customer Support  
    design:
      columns: '2'
      
  - block: markdown
    id: research
    content:
      title: Research
      text: |-
        How do you decide whether a more accurate ML system is worth the extra computing power it needs? What if it would also make predictions harder to explain? Or make decisions that unfairly disadvantage certain user groups? Or limit the range of devices you can run it on? I study how software teams navigate trade-offs like these, including less obvious ones.

        In my PhD research, I am exploring how improving one aspect of software quality can come at the expense of another, and how software architecture and machine learning operations (MLOps) shape these trade-offs. Drawing on the literature, case studies and interviews, my colleagues and I developed a framework embedding trade-off management into the MLOps workflow. [Read my licentiate thesis](/publication/2025thesis/)
    design:
      columns: '2'

  - block: collection
    id: recent
    content:
      title: Publications
      count: 8
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      columns: '2'
      view: compact
  
  - block: markdown
    id: teaching
    content:
      title: Teaching
      text: |-
        <div class="ew-catalog" role="group" aria-label="Filter teaching activities">
        <input type="radio" name="ew-filter" class="ew-choice" id="ew-all" checked><label for="ew-all">All</label>
        <input type="radio" name="ew-filter" class="ew-choice" id="ew-current"><label for="ew-current">Current</label>
        <input type="radio" name="ew-filter" class="ew-choice" id="ew-past"><label for="ew-past">Past</label>
        <input type="radio" name="ew-filter" class="ew-choice" id="ew-courses"><label for="ew-courses">Courses</label>
        <input type="radio" name="ew-filter" class="ew-choice" id="ew-supervision"><label for="ew-supervision">Supervision</label>
        <div class="ew-teaching">
        <article class="ew-card ew-course" data-type="course" data-period="current">
        <span class="ew-kind">BSc course</span>
        <h3>Agile Software Project Management</h3>
        <ul class="ew-meta">
        <li class="ew-school">University of Gothenburg</li>
        <li class="ew-dates">2023 – Present</li>
        <li data-mode="On-site"></li>
        </ul>
        </article>
        <article class="ew-card ew-bsc" data-type="supervision" data-period="current">
        <span class="ew-kind">BSc supervision</span>
        <h3>BSc Thesis Supervision (SE)</h3>
        <ul class="ew-meta">
        <li class="ew-school">University of Gothenburg</li>
        <li class="ew-dates">2023 – Present</li>
        <li data-mode="On-site"></li>
        </ul>
        </article>
        <article class="ew-card ew-msc" data-type="supervision" data-period="current">
        <span class="ew-kind">MSc supervision</span>
        <h3>MSc Thesis Supervision (SE)</h3>
        <ul class="ew-meta">
        <li class="ew-school">University of Gothenburg</li>
        <li class="ew-dates">2023 – Present</li>
        <li data-mode="On-site"></li>
        </ul>
        </article>
        <article class="ew-card ew-course" data-type="course" data-period="past">
        <span class="ew-kind">MSc course</span>
        <h3>Business Intelligence Tools</h3>
        <ul class="ew-meta">
        <li class="ew-school">Ural Federal University</li>
        <li class="ew-dates">2022 – 2023</li>
        <li data-mode="Remote"></li>
        </ul>
        </article>
        <article class="ew-card ew-course" data-type="course" data-period="past">
        <span class="ew-kind">MSc course</span>
        <h3>Internet Marketing</h3>
        <ul class="ew-meta">
        <li class="ew-school">Ural Federal University</li>
        <li class="ew-dates">2022 – 2023</li>
        <li data-mode="Remote"></li>
        </ul>
        </article>
        </div>
        </div>
    design:
      columns: '2'


  
  
  - block: accomplishments
    id: talks
    content:
      # Note: `&shy;` is used to add a 'soft' hyphen in a long heading.
      title: 'Talks'
      subtitle:
      # Date format: https://docs.hugoblox.com/customization/#date-format
      date_format: Jan 2006
      # Accomplishments.
      #   Add/remove as many `item` blocks below as you like.
      #   `title`, `organization`, and `date_start` are the required parameters.
      #   Leave other parameters empty if not required.
      #   Begin multi-line descriptions with YAML's `|2-` multi-line prefix.
      items:
        - date_start: '2026-09-03'
          icon: seaa1
          organization: Speaker, Euromicro DSD/SEAA (Advanced Applications), Kraków
          organization_url: https://dsd-seaa.com/seaa2026/
          title:  SEAA Conference 2026
        - date_start: '2025-11-05'
          icon: isaps
          organization: Participant, Lorentz Workshop Center, Leiden
          organization_url: https://www.lorentzcenter.nl/international-software-architecture-phd-school-25-isaps.html
          title:  ISAPS PhD School 2025 
        - date_start: '2025-10-29'
          icon: rub
          organization: Guest Researcher, Ruhr University Bochum, Bochum
          organization_url: https://se.rub.de/
          title:  ISSElab Research Visit 2025
        - date_start: '2025-10-17'
          icon: gu
          organization: Speaker, University of Gothenburg, Gothenburg
          organization_url: https://www.gu.se/en
          title:  GU Licentiate Seminar 2025
        - date_start: '2025-09-10'
          icon: seaa
          organization: Speaker, Euromicro DSD/SEAA (Advanced Applications), Salerno
          organization_url: https://dsd-seaa.com/seaa2025/
          title:  SEAA Conference 2025
        - date_start: '2025-06-10'
          icon: staf
          organization: Speaker, STAF (Software Technologies), Koblenz
          organization_url: https://conf.researchr.org/home/staf-2025/ecmfa-2025
          title:  ECMFA Conference 2025
        - date_start: '2025-04-10'
          icon: gaia2
          organization: Participant, Artificial Intelligence Alliance, Gothenburg
          organization_url: https://www.gaia.fish/events/2025-gaia-conference
          title:  GAIA Conference 2025
        - date_start: '2025-03-31'
          icon: sac
          organization: Speaker, ACM SAC (Applied Computing), Catania
          organization_url: https://www.sigapp.org/sac/sac2025/ 
          title:  SIGAPP SAC Conference 2025
        - date_start: '2024-04-15'
          icon: cain
          organization: Speaker, IEEE/ACM CAIN (AI Engineering), Lisbon
          organization_url: https://conf.researchr.org/home/cain-2024
          title:  CAIN Conference 2024
        - date_start: '2024-04-14'
          icon: icse
          organization: Participant, IEEE/ACM ICSE (Software Engineering), Lisbon
          organization_url: https://conf.researchr.org/home/icse-2024
          title:  ICSE Conference 2024
        - date_start: '2024-03-27'
          icon: gaia
          organization: Participant, Artificial Intelligence Alliance, Gothenburg
          organization_url: https://www.gaia.fish/events/2024-gaia-conference
          title:  GAIA Conference 2024
        - date_start: '2023-10-30'
          icon: siren
          organization: Speaker, Chalmers University, Gothenburg
          organization_url: https://sirensweden.github.io/#swedish-requirements-engineering-network 
          title:  SiREN Meeting 2023
        - date_start: '2021-09-01'
          icon: ovik
          organization: Participant, High Coast Hub, Örnsköldsvik
          organization_url: https://highcoasthub.com/the-high-coast-international-day
          title: The High Coast International Day 2021
        - date_start: '2021-04-23'
          icon: ivus
          organization: Speaker, Kaunas University of Technology, Kaunas
          organization_url: https://www.knf.vu.lt/ivus2021
          title: IVUS Conference 2021
        - date_start: '2021-03-01'
          icon: coursera
          organization: Participant, Erasmus University, Rotterdam
          organization_url: https://www.coursera.org/learn/innovation-management
          title: Innovation Management Course 2021
        - date_start: '2018-10-01'
          icon: jet
          organization: Front-End Developer Intern, JetStyle, Ekaterinburg
          organization_url: https://jet.style/
          title: JetStyle Internship 2018
    design:
      columns: '2'

  - block: portfolio
    id: music
    content:
      title: Music
      filters:
        folders:
          - project
      # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
      default_button_index: 0
      # Filter toolbar (optional).
      # Add or remove as many filters (`filter_button` instances) as you like.
      # To show all items, set `tag` to "*".
      # To filter by a specific tag, set `tag` to an existing tag name.
      # To remove the toolbar, delete the entire `filter_button` block.
    design:
      # Choose how many columns the section has. Valid values: '1' or '2'.
      columns: '1'
      view: compact
      # For Showcase view, flip alternate rows?
      flip_alt_rows: false


      
#  - block: collection
#    id: posts
#    content:
#      title: Wanderlust
#      subtitle: ''
#      text: ''
#      # Choose how many pages you would like to display (0 = all pages)
#      count: 0
#      # Filter on criteria
#      filters:
#        folders:
#          - post
#        author: ""
#        category: ""
#        tag: ""
#        exclude_featured: false
#        exclude_future: false
#        exclude_past: false
#        publication_type: ""
#      # Choose how many pages you would like to offset by
#      offset: 0
#      # Page order: descending (desc) or ascending (asc) date.
#      order: desc
#    design:
#      # Choose a layout view
#      view: list
#      columns: '2'

  - block: markdown
    id: posts
    content:
      title: Wanderlust
      subtitle: ''
      text: |2-
        <div class="row">
          <div class="col-md-6">
            <h3>Nothern Europe</h3>
            <ul>
              <li><a href="/post/sweden/">🇸🇪 Sweden</a></li>
              <li><a href="/post/aland/">🇦🇽 Åland Islands</a></li>
              <li><a href="/post/denmark/">🇩🇰 Denmark</a></li>
              <li><a href="/post/estonia/">🇪🇪 Estonia</a></li>
              <li><a href="/post/finland/">🇫🇮 Finland</a></li>
              <li><a href="/post/latvia/">🇱🇻 Latvia</a></li>
              <li><a href="/post/lithuania/">🇱🇹 Lithuania</a></li>
              <li><a href="/post/norway/">🇳🇴 Norway</a></li>
            </ul>
          <h3>Western Europe</h3>
            <ul>
              <li><a href="/post/austria/">🇦🇹 Austria</a></li>
              <li><a href="/post/belgium/">🇧🇪 Belgium</a></li>
              <li><a href="/post/france/">🇫🇷 France</a></li>
              <li><a href="/post/germany/">🇩🇪 Germany</a></li>
              <li><a href="/post/liechtenstein/">🇱🇮 Liechtenstein</a></li>
              <li><a href="/post/luxembourg/">🇱🇺 Luxembourg</a></li>
              <li><a href="/post/monaco/">🇲🇨 Monaco</a></li>
              <li><a href="/post/netherlands/">🇳🇱 Netherlands</a></li>
            </ul>
            <h3>Eastern Europe</h3>
            <ul>
              <li><a href="/post/bulgaria/">🇧🇬 Bulgaria</a></li>
              <li><a href="/post/czechia/">🇨🇿 Czechia</a></li>
              <li><a href="/post/hungary/">🇭🇺 Hungary</a></li>
              <li><a href="/post/poland/">🇵🇱 Poland</a></li>
              <li><a href="/post/romania/">🇷🇴 Romania</a></li>
              <li><a href="/post/slovakia/">🇸🇰 Slovakia</a></li>
            </ul>
            <h3>Western Asia</h3>
            <ul>
              <li><a href="/post/armenia/">🇦🇲 Armenia</a></li>
              <li><a href="/post/cyprus/">🇨🇾 Cyprus</a></li>
              <li><a href="/post/georgia/">🇬🇪 Georgia</a></li>
              <li><a href="/post/jordan/">🇯🇴 Jordan</a></li>
              <li><a href="/post/turkey/">🇹🇷 Türkiye</a></li>
            </ul>
          </div>

          <div class="col-md-6">
            <h3>Southern Europe</h3>
            <ul>
            <li><a href="/post/albania/">🇦🇱 Albania</a></li>
            <li><a href="/post/andorra/">🇦🇩 Andorra</a></li>
            <li><a href="/post/bosnia/">🇧🇦 Bosnia and Herzegovina</a></li>
            <li><a href="/post/croatia/">🇭🇷 Croatia</a></li>
            <li><a href="/post/gibraltar/">🇬🇮 Gibraltar</a></li>
            <li><a href="/post/greece/">🇬🇷 Greece</a></li>
            <li><a href="/post/italy/">🇮🇹 Italy</a></li>
            <li><a href="/post/malta/">🇲🇹 Malta</a></li>
            <li><a href="/post/montenegro/">🇲🇪 Montenegro</a></li>
            <li><a href="/post/macedonia/">🇲🇰 North Macedonia</a></li>
            <li><a href="/post/portugal/">🇵🇹 Portugal</a></li>
            <li><a href="/post/sanmarino/">🇸🇲 San Marino</a></li>
            <li><a href="/post/serbia/">🇷🇸 Serbia</a></li>
            <li><a href="/post/slovenia/">🇸🇮 Slovenia</a></li>
            <li><a href="/post/spain/">🇪🇸 Spain</a></li>
            <li><a href="/post/vatican/">🇻🇦 Vatican</a></li>
            </ul>
            <h3>Central Asia</h3>
            <ul>
              <li><a href="/post/kazakhstan/">🇰🇿 Kazakhstan</a></li>
              <li><a href="/post/kyrgyzstan/">🇰🇬 Kyrgyzstan</a></li>
            </ul>
            <h3>Northern Africa</h3>
            <ul>
              <li><a href="/post/egypt/">🇪🇬 Egypt</a></li>
            </ul>
            <h3>Southern Asia</h3>
            <ul>
              <li><a href="/post/india/">🇮🇳 India</a></li>
            </ul>
            <h3>South-Eastern Asia</h3>
            <ul>
              <li><a href="/post/thailand/">🇹🇭 Thailand</a></li>
            </ul>
          </div>
        </div>
    design:
      columns: '1'
  
  - block: contact
    id: contact
    content:
      title: Contacts
      email: indykov@chalmers.se
      address:
        street: 5 Hörselgången (office 411)
        city: Gothenburg
        postcode: 'Sweden'
        country: Sweden
        country_code: SE
      # Choose a map provider in `params.yaml` to show a map from these coordinates
      coordinates:
        latitude: '57.70629'
        longitude: '11.93853'  
      # Automatically link email and phone or display as text?
      autolink: true
      design:
      columns: '2'
---
