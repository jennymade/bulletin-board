<script lang="ts">
  /* hero gif imports */
  import blacksf from "#lib/thumbnails/blacksf-pt1-topper.mp4";
  import blacksf2 from "#lib/thumbnails/blacksf-pt2-topper.mp4";
  import powellst from "#lib/thumbnails/powellst.mp4";
  import aibayarea from "#lib/thumbnails/aibayarea.mp4";
  // import psychholds from "#lib/thumbnails/psychholds.mp4";
  import blacksfdemographics from "#lib/thumbnails/blacksf-pt2-demographics.mp4";
  import cafaultsmap from "#lib/thumbnails/cafaultsmap.mp4";
  import cafaulttypes from "#lib/thumbnails/cafaulttypes.mp4";
  import crapt1dataviz from "#lib/thumbnails/cra-pt1-dv.mp4";
  import covidwastewater from "#lib/thumbnails/covid-wastewater.mp4";
  import koreancomfortfood from "#lib/thumbnails/koreancomfortfood.mp4";
  import birdmigration from "#lib/thumbnails/birdmigration.mp4";
  import satellites from "#lib/thumbnails/satellites.mp4";
  import airbnbsf from "#lib/thumbnails/airbnbsf.mp4";
  import aigovusage from "#lib/thumbnails/aigovusage.mp4";
  import explicitlicenses from "#lib/thumbnails/explicit-license-plates.png";

  /** note specific**/
  import NoteCard from "#lib/components/NoteCard.svelte";

  /* alt desc is non-negotiable if image is involved */
  type Note = {
    id: string;
    image?: string;
    alt?: string;
    title?: string;
    description?: string;
  };

  /* replaced design | dataviz | illustration | research with string*/
  type Section = {
    category: string;
    heading: string;
    symbol: string;
    notes: Note[];
  };

  /* what should populate in each modal */
  /* nope — get this all from 'sections' instead of making a new Array of objects */
  type ProjectDescription = {
    id: string;
    title: string;
    desc: string;
    image1?: string;
    image2?: string;
  };

  /* where you can adjust which projects you show in each section */
  const sections: Section[] = [
    {
      category: "design",
      heading: "design",
      symbol: "✴",
      notes: [
        {
          id: "blacksf2",
          image: blacksf2,
          alt: "The history and sale of one Bayview house highlights a broader demographic shift of Black families moving away from San Francisco.",
        },
        {
          id: "blacksf",
          image: blacksf,
          alt: "Black families began moving to San Francisco in the 1940s seeking greater economic opportunity during World War II. Over the next few decades, they settled in neighborhoods from the Fillmore to the Bayview. The city's Black population reached its peak in 1970 before starting to decline. New data shows how the reversal reshaped every neighborhood, including three historically Black enclaves.",
        },
        {
          id: "powellst",
          image: powellst,
          alt: "Karin Flood remembers stepping out of her office at the corner of Powell and Market streets in San Francisco before the pandemic and facing shoulder-to-shoulder crowds outside. 'It was Times Square West,' she said. 'The kind of hustle and bustle and excitement you only get in a big city.' Stepping out of Powell and Market today finds a different scene.",
        },
        {
          id: "aibayarea",
          image: aibayarea,
          alt: "TKTK",
        },
      ],
    },
    {
      category: "dataviz",
      heading: "dataviz",
      symbol: "✧",
      notes: [
        {
          id: "bayviewdemographics",
          image: blacksfdemographics,
          title: "Demographic changes in the Bayview neighborhood over time",
          alt: "Demographic changes in the Bayview neighborhood over time.",
        },
        {
          id: "cafaultsmap",
          image: cafaultsmap,
          title:
            "Mapping California's major faults and surrounding active faults",
          alt: "California's major faults, mapped in this interactive Maplibre map and color coded, and all surrounding active faults (with dotted lines representing blind faults and solid lines representing surface faults). The ones in solid orange and blue are closest and most pertinent to the Bay Area: the San Andreas Fault (Zone) (orange) and the Hayward-Rodgers Creek Fault (blue).",
        },
        {
          id: "covidwastewater",
          image: covidwastewater,
          alt: "From 2019 to 2024, the state cited for-profit psychiatric hospitals over 17 potentially preventable deaths, 77 improper restraints or seclusion of patients and 128 physical or sexual assaults of patients",
        },
        // {
        //   id: "psychholds",
        //   image: psychholds,
        //   alt: "From 2019 to 2024, the state cited for-profit psychiatric hospitals over 17 potentially preventable deaths, 77 improper restraints or seclusion of patients and 128 physical or sexual assaults of patients",
        // },
        {
          id: "clean-records",
          image: crapt1dataviz,
          alt: "Behind locked drawers of file cabinets, in police departments all over California, sit documents no one is supposed to see.Known as clean-record agreements, they conceal the misconduct of hundreds of officers, helping them land new jobs in law enforcement. These documents have been secret — until this investigation.",
        },
      ],
    },
    {
      category: "illustration",
      heading: "illustration",
      symbol: "✽",
      notes: [
        {
          id: "korean-food",
          image: koreancomfortfood,
          title: "Illustrating Korean comfort food in the Bay Area",
          alt: "A gif rotating between illustrations of galbitang, soondaeguk, kimbap, tteokmanduguk and the taeguk half red half blue symbol all framed within the korean flag",
        },
        {
          id: "bird-migration",
          image: birdmigration,
          alt: "A gif rotating between illustrations of Coyote Hills, Farallon Islands and Rodeo Lagoon, three important stops in the Bay Area for bird migration pathways",
        },
        {
          id: "satellites",
          image: satellites,
          alt: "Low Earth orbit satellites orbit points on the Earth and are much closer to the ground. They can link with other satellites to create internet connectivity and are the ones made by Starlink. Geostationary orbit satellites fly much higher above earth and stay parked above a fixed point on the equator. They're typically used by satellite TV providers to provide broad service coverage.",
        },
        {
          id: "cafaulttypes",
          image: cafaulttypes,
          alt: "In California, there are several different types of faults, with one of the most common being strike-slip faults. These faults occur when two blocks of rock slide past each other horizontally, often resulting in earthquakes. Another type is the reverse fault, where an overlying piece of rock is pushed upward relative to the diving block. Each fault type has distinct characteristics and can significantly impact the surrounding landscape and communities.",
        },
        // {
        //   id: "explicitlicenses",
        //   image: explicitlicenses,
        //   title:
        //     "These license plates were deemed too lewd for the California DMV",
        //   description:
        //     "Want to tell the world you’re “RACIST”? Taunt the car you pass on the highway to “KSMYAS5”? Force passersby to read “69MMHMM”? Not on the California Department of Motor Vehicles’ watch. The DMV rejected almost 7,000 requests for personalized plates in the first eight months of 2023. The Chronicle obtained the data for a look at some of the more surprising rejections, many of which are indeed frown-worthy.",
        //   alt: "A pile of real license plate combos that were rejected by the California DMV, including, but not limited to: KSMYAS5, THTBCH, NOFXXX, ANXS AF and RACIST",
        // },
      ],
    },
    {
      category: "research",
      heading: "research",
      symbol: "❖",
      notes: [
        {
          id: "airbnbsf",
          image: airbnbsf,
          title:
            "Visualizing and analyzing Airbnb listings in San Francisco by neighborhood",
          description: "TKTK",
          alt: "In 2017, the Mission District had the largest share of Airbnb listings in San Francisco with 12.5% while the Downtown/Civic Center area had under half of that at 5.4% of the city's listings. Nearly a decade later, Downtown/Civic Center now has the largest share of Airbnb listings in the city with 9.7% while the Mission District has dropped to 7.5% of the city's listings due to the city's new short-term rental regulations and enforcement as well as COVID-19's impact on tourism and travel patterns.",
        },
        {
          id: "aigovusage",
          image: aigovusage,
          title: "FOIAing San Francisco's government AI usage",
          description:
            "Inspired by KNKX and Cascade PBS coverage of local government AI usage (uncovering in the process how the city of Bellingham, WA's draft AI policy was created with the help of ChatGPT), I saw that it had been nearly a year since the city made Microsoft Copilot available to all city staff and FOIAed nearly every city department in San Francisco for ChatGPT and CoPilot usage data.",
          alt: "Since introducing Copilot to its staff mid-last year, San Francisco's city government's usage of the AI assistant over doubled between July 2025 and March 2026, measured by messages sent and received.",
        },
      ],
    },
  ];

  /** modal-specific **/
  let dialog = $state<HTMLDialogElement | undefined>(undefined);
  let visible = $state(false);
  let selectedNoteTitle = $state<string | undefined>(undefined);
  let selectedNoteDesc = $state<string | undefined>(undefined);

  function openDetails(Note?: {
    id: string;
    title: string;
    description: string;
  }) {
    dialog?.showModal();
    visible = true;
    selectedNoteTitle = Note?.title;
    selectedNoteDesc = Note?.description;
  }

  function closeModal() {
    dialog?.close();
    visible = false;
    selectedNoteTitle = undefined;
    selectedNoteDesc = undefined;
  }

  /* for copying email */
  function copyEmailToClipboard() {
    navigator.clipboard.writeText("kwonjseo@gmail.com");
    /* this animation currently only runs once because copyIndicator now has the class showCopyIndicator*/
    document.getElementById("copyIndicator").classList.add("showCopyIndicator");
  }
</script>

<svelte:head>
  <meta charset="utf-8" />
  <title>jenny's whiteboard</title>
</svelte:head>

<!-- to do: sharpie as cursor? something to do with a sharpie -->

<!-- to fix: if animation on fold hover/focus doesn't work, take tabIndex away from the fold — only leave for post-it -->

<div class="whiteBoard">
  <div class="websiteHeader">
    <div>
      <h1>
        <!--use jenny kwon or jennymade?-->
        <span class="jennyfont">jenny kwon</span><span class="definition">
          they/them
        </span>
      </h1>
    </div>
    <p>
      data-oriented visual designer-developer experienced at ideating, grabbing
      and transforming messy data into clear, insightful storytelling
    </p>
    <p class="socialLinks">
      <a
        href="https://drive.google.com/file/d/1wZH1PEBVWHrw-L12Tg9NLdPZ7PnK-dnR/view?usp=sharing"
      >
        resume
      </a> <span class="interpunctStar">✶</span>
      <a href="https://www.linkedin.com/in/kwonjs/">linkedin</a>
    </p>
  </div>

  <div class="notesScrollSection">
    <div class="notesParentWrapper">
      <div class="scrollInstructions">
        <p>scroll down <span class="scrollIndicator">👇</span></p>
        <p class="scrollDisclaimer">
          window moves <b>right to left</b> as you scroll
        </p>
      </div>
      <ul class="notesScrollTrack">
        {#each sections as section (section.category)}
          <li class="{section.category} notesContainer">
            <h2 class="sectionHed">
              <a class={section.category} href="#">{section.heading}</a><span>
                {section.symbol}
              </span>
            </h2>

            <ul>
              {#each section.notes as note (note.id)}
                <NoteCard
                  {note}
                  category={section.category}
                  activate={() => openDetails(note)}
                />
              {/each}
            </ul>
          </li>
        {/each}
      </ul>
      <!-- modal after clicking on each note -->
      {#if visible}
        <dialog
          bind:this={dialog}
          class="modal backdrop-blur"
          onclose={closeModal}
        >
          <h2 class="projectTitle">
            {selectedNoteTitle}
          </h2>
          <div
            class="projectDesc"
            dangerouslySetInnerHTML={{
              __html: `<p>${selectedNoteDesc}</p>`,
            }}
          ></div>
          <button class="closeModal" type="button" onclick={closeModal}>
            x
          </button>
        </dialog>
      {/if}
    </div>
  </div>
  <div class="footer">
    <div>
      let's collaborate: <span
        title="click to copy my email!"
        class="email"
        onclick={copyEmailToClipboard}
      >
        kwonjseo at gmail dot com
      </span><span id="copyIndicator">copied!</span>
    </div>
    <div class="madewithsvelte">made with love and svelte</div>
  </div>
</div>

<style>
  :root {
    /**** defining variables in the root ****/
    --wbBorder: 0.75rem;
    --notesTotalWidth: 1000vw;

    --noteHeight: 15rem;
    --noteWidth: 15rem;

    --mobilePan: -50vw;

    @media screen and (max-width: 672px) {
      --noteHeight: 15rem;
      --noteWidth: 15rem;
      --mobilePan: -150vw;
    }

    --maxHeight: 500px;
    --whiteboardColor: #fff;

    /* colors should match resume sections for design/visual continuity */
    --designBg: rgba(227, 255, 115, 0.75);
    --datavizBg: rgba(255, 189, 89, 0.75);
    --illoBg: rgba(230, 184, 255, 0.75);
    --researchBg: rgba(184, 254, 255, 0.75);

    /* in cymk, the k value is 10% instead of 0% like in the background*/
    --designFold: rgba(204, 230, 103, 1);
    --datavizFold: rgba(230, 170, 80, 1);
    --illoFold: rgba(207, 165, 230, 1);
    --researchFold: rgba(165, 230, 230, 1);

    /* adjust: how much do you want each thumbnail to match the section color */
    --noteFilter: opacity(95%);
    /* adjust: how much do you want the thumbnail to take up the note area: 0 (hero image isn't visible at all) -1 (the note color isn't visible at all — only hero image (no border))*/
    --noteVisibility: 1;
  }

  :global(body) {
    cursor: none;
  }

  /* styling for all links on portfolio page */
  a {
    text-decoration: none;
    color: #000;
  }

  a:active,
  a:hover,
  a:focus {
    text-decoration-style: wavy;
    text-decoration-line: underline;
    text-decoration-thickness: 2.5px;
    text-underline-offset: 1px;
    text-decoration-skip-ink: auto;

    &.design {
      text-decoration-color: var(--designFold);
    }

    &.dataviz {
      text-decoration-color: var(--datavizFold);
    }

    &.illustration {
      text-decoration-color: var(--illoFold);
    }

    &.research {
      text-decoration-color: var(--researchFold);
    }
  }

  .whiteBoard {
    cursor: url("src/lib/cursor/cursorWhiteboardMarker.png"), auto;
    background-color: var(--whiteboardColor);
    border-radius: 0.5rem;
    /* overflow-y: auto; */
    height: 100vh;

    @media (max-width: 640px) {
      border: 0;
      border-radius: 0.5rem;
    }
  }

  .websiteHeader {
    font-family: sans-serif;
    background-color: white;
    /* border: 1.5px solid #c9c9c9; */
    padding-top: 1rem;
    padding-left: 1rem;
    padding-bottom: 0.5rem; /* adjust */
    margin: 1rem auto;
    max-width: 640px;
    text-align: center;

    .jennyfont {
      font-family: "jennymadeFontV2", sans-serif;
      /* letter-spacing: -0.1rem; */
      font-size: 108px;
      line-height: 0.75;
    }

    .definition {
      font-family: "jennymadeFontV2", sans-serif;
      /* letter-spacing: -0.1rem; */
      font-size: 36px;
      color: #aaaaaa;
    }

    p {
      font-family: "Futura PT", sans-serif;
      font-weight: 300;
      letter-spacing: -0.01rem;
      font-size: 24px;
      font-weight: 400px;
    }

    .socialLinks {
      /* "Futura PT", sans-serif; */
      font-family: "jennymadeFontV2", sans-serif;
      font-weight: 300;
      letter-spacing: -0.01rem;
      font-size: 2rem;
      font-weight: 400px;

      .interpunctStar {
        font-size: 12px;
        vertical-align: middle;
      }

      a {
        text-decoration: none;
        color: #000;
      }

      a:active,
      a:hover,
      a:focus {
        text-decoration-style: wavy;
        text-decoration-line: underline;
        text-decoration-thickness: 2.5px;
        text-underline-offset: 1px;
        text-decoration-skip-ink: auto;
        text-decoration-color: #000;
      }
    }

    /* styling header section for mobile */
    @media (max-width: 640px) {
      text-align: left;
      margin: 1.5rem;

      .jennyfont {
        font-size: 84px;
      }

      .definition {
        font-size: 36px;
      }

      p {
        font-size: 24px;
      }
    }
  }

  ul {
    list-style: none;
  }

  /* animating the scroll indicator */
  /* you can't nest this inside website header */
  .scrollIndicator {
    display: inline-block;
    animation: bounce 2s infinite ease-in-out;
  }

  @keyframes bounce {
    0%,
    100% {
      transform: translate3d(0, 0, 0);
    }
    50% {
      transform: translate3d(0, 5px, 0);
    }
  }

  /* fallback horizontal scrolling: swipe or scroll the row sideways directly. */
  .whiteBoard {
    height: 100vh;
  }

  .notesParentWrapper {
    height: 100vh;
    overflow: hidden;
  }

  .notesScrollTrack {
    display: flex;
    width: 100%;
    height: 100%;
    overflow-x: auto;
    scroll-snap-type: x mandatory;

    column-gap: clamp(10px, 20px, 30px);
  }

  /* styling for horizontal scrolling */
  /* vertical scrolling moves the track sideways. */
  @supports (animation-timeline: view()) {
    .whiteBoard {
      height: auto;
    }

    .notesScrollSection {
      height: 1000vh;
      view-timeline: --horizontal block;
    }

    .notesParentWrapper {
      position: sticky;
      top: 0;
    }

    .scrollInstructions {
      font-family: "Futura PT", sans-serif;
      text-align: center;
      margin: 0 auto;
      p {
        font-size: 24px;
        font-weight: 400;
        color: #676767;
      }
      .scrollDisclaimer {
        font-weight: 200;
        margin-top: -1.5rem;
        font-size: 16px;
        color: #909090;
      }
    }

    .notesScrollTrack {
      /* replacing var(--notesTotalWidth); */
      width: max-content;
      overflow: visible;
      scroll-snap-type: none;
      animation: pan 1ms linear both;
      animation-timeline: --horizontal;
      animation-range: contain 0% contain 100%;
    }

    @keyframes pan {
      from {
        transform: translate3d(0, 0, 0);
      }
      to {
        /* transform: translate3d(var(--mobilePan), 0, 0); */
        transform: translate3d(calc(100vw - 100%), 0, 0);
      }
    }
  }

  /* accessibility: for reduced motion */
  @media (prefers-reduced-motion: reduce) {
    .notesScrollSection {
      height: auto;
    }

    .notesParentWrapper {
      position: static;
      height: auto;
      min-height: 100vh;
      overflow: visible;
    }

    .notesScrollTrack {
      width: 100%;
      min-height: 100vh;
      overflow-x: auto;
      overflow-y: hidden;
      scroll-snap-type: none;
      animation: none;
      transform: none;
    }
  }

  .sectionHed {
    font-family: "jennymadeFontV2", sans-serif;
    font-size: 72px;
    /* adjust - either 300 or 700 */
    font-weight: 300;
    line-height: 0.75;
    text-align: center;
    letter-spacing: -0.2rem;
  }

  .notesParentWrapper {
    display: flex;
    flex-direction: column;

    /* to make the horizontal scrolling work */
    position: sticky;
    top: 0;
    height: 100vh;
    overflow: hidden;

    /* for debugging */
    /* border: 2px solid #000; */
  }

  .notesContainer {
    width: 50vw;
    /* should i just instead do flex-basis: 50vw; */
    flex: 0 0 50vw; /* setting base size of each section to 50vw */
    margin: 0 auto;
    /* why is there so much space between website header and notesContainer */
    /* overflow-y: auto; */
    margin-top: -3rem;

    /* for debugging */
    /* border: 1px solid #000; */

    /* the color symbol by each sectionHed */
    span {
      font-size: 36px;
      vertical-align: text-top;
      padding-left: 6px;
    }

    ul {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;

      width: 100%;
      max-width: calc(
        var(--noteWidth) * 2 + 1rem
      ); /* max of two notes in one row */
      margin: 0 auto;
      padding: 0;
    }

    /* for mobile widths */
    @media (max-width: 672px) {
      width: 100vw;
      flex-basis: 100vw;
      overflow-y: scroll;
    }
  }

  .notesContainer.design span {
    color: var(--designFold);
  }

  .notesContainer.dataviz span {
    color: var(--datavizFold);
  }

  .notesContainer.illustration span {
    color: var(--illoFold);
  }

  .notesContainer.research span {
    color: var(--researchFold);
  }

  /* this style applies to whichever notesContainer section is FIRST (in this case, design) */
  .notesContainer.design {
    /* to counter the 1rem margin */
    @media (max-width: 672px) {
      margin-left: -3rem;
    }
  }

  .footer {
    text-align: center;
    font-family: "jennymadeFontV2";
    margin: 1rem;
    font-size: 36px;
    padding-top: 1rem;
    height: 50px;

    /* for mobile */
    @media (max-width: 640px) {
      text-align: left;
    }

    .email:hover,
    .email:focus,
    .email:active {
      cursor: pointer;
      text-decoration-style: wavy;
      text-decoration-line: underline;
      text-decoration-thickness: 2.5px;
      text-underline-offset: 1px;
      text-decoration-skip-ink: auto;
      text-decoration-color: #000;
    }

    .madewithsvelte {
      font-size: 18px;
      padding-top: 1rem;

      @media (max-width: 640px) {
        padding-bottom: 36px;
      }
    }
  }

  #copyIndicator {
    display: inline-block;
    opacity: 0;
    vertical-align: text-top;
    font-size: 18px;
  }

  .showCopyIndicator {
    /* opacity: 0; */
    vertical-align: text-top;
    font-size: 18px;
    text-decoration: none !important;
    animation: disappear 2s 1 ease-in-out;
  }

  @keyframes disappear {
    0% {
      opacity: 1;
      transform: translate3d(0, 0, 0);
    }
    100% {
      opacity: 0;
      transform: translate3d(0, -10px, 0);
    }
  }

  /* styling the modal */

  dialog {
    background-color: #fff;
    border: none;
    height: 50vh;
    width: 80vw;
  }

  .backdrop-blur::backdrop {
    backdrop-filter: blur(4px);
  }

  .modal {
    .projectTitle {
      padding: 0 2rem 0 2rem;
      font-family: "Futura PT", sans-serif;
      font-size: 36px;
      font-weight: 700;
    }

    .projectDesc {
      padding: 0 2rem 0 2rem;
      font-family: "Futura PT", sans-serif;
      font-size: 24px;
      font-weight: 300;
    }

    .closeModal {
      font-family: "jennymadeFontV2", sans-serif;
      font-size: 36px;
      background: none;
      border: none;
      position: absolute;
      top: 12px;
      right: 12px;
    }

    .closeModal:hover,
    .closeModal:focus {
      cursor: pointer;
      border: 2px dashed #000;
    }
  }
</style>
