---
permalink: /
title: "Nuri Ryu"
author_profile: true
redirect_from: 
  - /about/
  - /about.html

excerpt: |
  <span style="font-size: 0.7em;">
    I am a Ph.D student at the <a href="https://cg.postech.ac.kr/" style="color: #a76bcf;">POSTECH Computer Graphics Lab</a>
    supervised by <a href="https://www.scho.pe.kr/" style="color: #a76bcf;">Prof. Sunghyun Cho</a>.<br>
    My research focuses on 2D/3D generative models and neural rendering.<br>
    I am particularly passionate about making 3D modeling more accessible to the general public by allowing users to create 3D assets just from a single image or a simple text prompt.<br>
    For more information, please check out my publications.
  </span>
classes: wide
header:
  overlay_image: /assets/images/background_cropped.jpg
  overlay_filter: 0.75 # same as adding an opacity of 0.5 to a black background
  caption: "Gyeongju, South Korea"
  actions:
    - label: "About My Work"
      url: "/#publications"
---

<head>
  <!-- Include FontAwesome for icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.4/css/all.min.css">
  <style>
    table {
      width: 100%;
      border-collapse: collapse;
    }
    table td {
      border: none; /* Make borders invisible */
      padding: 5px;
      vertical-align: top;
    }
    .date {
      width: 20%;
      font-size: 0.9em; /* Make the date slightly smaller */
      white-space: nowrap; /* Prevent date from breaking */
    }
    .content {
      width: 80%;
    }
    .publication-image {
      width: 30%;
    }
    .publication-details {
      width: 70%;
      padding-left: 10px;
    }
    .publication-details h4 {
      font-size: 1.2em; /* Adjust the title font size */
      margin-top: 0; /* Ensure the title is aligned to the top */
      margin-bottom: 0; /* Remove margin below title */
    }
    .publication-details .authors {
      font-size: 0.9em; /* Adjust the font size */
      margin-top: 0; /* Ensure no space above authors */
      margin-bottom: 5px; /* Add space below authors */
    }
    .publication-details .conference {
      font-size: 0.9em; /* Adjust the font size */
      margin-top: 5px; /* Add space above conference */
      margin-bottom: 5px; /* Add space below conference */
    }
    .publication-details .links {
      margin-top: 10px; /* Add space above links */
    }
    .badge {
      display: inline-block;
      padding: 3px 7px; /* Make badges smaller */
      margin-right: 3px; /* Place badges closer to each other */
      border: 1px solid #ddd;
      border-radius: 3px;
      text-decoration: none;
      color: #fff;
      background-color: #444;
      font-size: 0.8em; /* Make font size smaller */
    }
    .badge:hover {
      background-color: #666;
    }
    .badge i {
      margin-right: 3px; /* Place icon closer to text */
    }
    .badge a {
      color: #fff; /* Ensure links in badges are white */
    }
    .bibtex {
      display: none;
      background-color: #222;
      color: #ddd;
      padding: 10px;
      border-radius: 5px;
      margin-top: 10px;
      font-family: monospace;
      white-space: pre-wrap;
      font-size: 0.7em; /* Match the font size of the authors */
      text-align: left; /* Left align the content */
      position: relative;
    }
    .copy-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      background-color: #444;
      color: #fff;
      border: none;
      padding: 5px;
      border-radius: 3px;
      cursor: pointer;
    }
    .copy-btn:hover {
      background-color: #666;
    }
  </style>
  <script>
    function toggleBibtex(id) {
      var bibtex = document.getElementById(id);
      if (bibtex.style.display === "none" || bibtex.style.display === "") {
        bibtex.style.display = "block";
      } else {
        bibtex.style.display = "none";
      }
    }

    function copyBibtex(id) {
      var bibtexContent = document.querySelector(`#${id} .bibtex-content`).innerText;
      navigator.clipboard.writeText(bibtexContent).then(function() {
        console.log('BibTeX copied to clipboard');
      }, function(err) {
        console.error('Failed to copy BibTeX', err);
      });
    }
  </script>
</head>

# Recent News
---

<table>
  <tr>
    <td class="date"><strong>12/2026</strong></td>
    <td class="content">
      Our paper on efficient score distillation without oversaturation and oversmoothing (DRSD) is accepted to <a href="https://3dvconf.github.io/2027/" target="_blank" style="color: #a76bcf;">3DV 2027</a>.
    </td>
  </tr>
  <tr>
    <td class="date"><strong>04/2026</strong></td>
    <td class="content">
      I began my research visit at <a href="https://www.ucsd.edu/" target="_blank" style="color: #a76bcf;">UC San Diego</a> as a visiting graduate student, hosted by <a href="https://cseweb.ucsd.edu/~ravir/" target="_blank" style="color: #a76bcf;">Prof. Ravi Ramamoorthi</a>.
    </td>
  </tr>
  <tr>
    <td class="date"><strong>02/2026</strong></td>
    <td class="content">
      Our paper on neural inter-reflection modeling for garment fold rendering is accepted to <a href="https://onlinelibrary.wiley.com/doi/10.1111/cgf.70348" target="_blank" style="color: #a76bcf;">Computer Graphics Forum</a> (Proc. Eurographics 2026).
    </td>
  </tr>
  <tr>
    <td class="date"><strong>11/2025</strong></td>
    <td class="content">
      Our paper on a novel structure-preservation loss (SPL) is accepted to <a href="https://wacv.thecvf.com/Conferences/2026" target="_blank" style="color: #a76bcf;">WACV 2026</a>.
    </td>
  </tr>
  <tr>
    <td class="date"><strong>05/2025</strong></td>
    <td class="content">
      Our paper on 3D Refinement (Elevate3D) is accepted to <a href="https://s2025.siggraph.org/" target="_blank" style="color: #a76bcf;">SIGGRAPH 2025</a>.
    </td>
  </tr>
  <tr>
    <td class="date"><strong>09/2023</strong></td>
    <td class="content">
      Our paper on 3D reconstruction from a single image (POP3D) is accepted to <a href="https://sa2023.siggraph.org/" target="_blank" style="color: #a76bcf;">SIGGRAPH Asia 2023</a>.
    </td>
  </tr>
  <tr>
    <td class="date"><strong>09/2022</strong></td>
    <td class="content">
      Our paper on 3D GAN adaptation to artistic drawings (Dr.3D) is accepted to <a href="https://sa2022.siggraph.org/" target="_blank" style="color: #a76bcf;">SIGGRAPH Asia 2022</a>.
    </td>
  </tr>
</table>


# Publications
---

<table>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/drsd.png" alt="DRSD teaser" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>Denoiser-Rectified Score Distillation for Efficient, High-Quality Visual Synthesis</h4>
      <div class="authors"><strong>Nuri Ryu</strong>, Jooeun Son, Sunghyun Cho</div>
      <div class="conference"><strong>3DV</strong>, Thessaloniki, Greece, 2027</div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/SceneFrom3D_overview.jpg" alt="SceneFrom3D overview" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>SceneFrom3D: Geometry-Conditioned Outdoor 3D Scene Generation via View Scheduling with Object-Level Control</h4>
      <div class="authors">Geonung Kim, Jeongeun Park, <strong>Nuri Ryu</strong>, Di Liu, Sunghyun Cho</div>
      <div class="conference">arXiv preprint, 2026</div>
      <div class="links">
        <a href="https://arxiv.org/abs/2607.04540" class="badge"><i class="fas fa-file-alt"></i>arXiv</a>
        <a href="https://github.com/KIMGEONUNG/SceneFrom3D" class="badge"><i class="fas fa-code"></i>Code</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex5')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex5" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex5')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@misc{kim2026scenefrom3dgeometryconditionedoutdoor3d,
  title = {SceneFrom3D: Geometry-Conditioned Outdoor 3D Scene Generation via View Scheduling with Object-Level Control},
  author = {Geonung Kim and Jeongeun Park and Nuri Ryu and Di Liu and Sunghyun Cho},
  year = {2026},
  eprint = {2607.04540},
  archivePrefix = {arXiv},
  primaryClass = {cs.GR},
  url = {https://arxiv.org/abs/2607.04540},
}
        </pre>
      </div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/eg_2026_small.png" alt="Image description" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>Neural Local Inter-reflection Modeling for Garment Fold Rendering</h4>
      <div class="authors">Jooeun Son, <strong>Nuri Ryu</strong>, Gyoonseo Kim, Joo Ho Lee, Seungyong Lee</div>
      <div class="conference"><strong>Computer Graphics Forum</strong> (Proc. Eurographics), 2026</div>
      <div class="links">
        <a href="https://spock-the-wizard.github.io/garment-fold-rendering/" class="badge"><i class="fas fa-external-link-alt"></i>Project</a>
        <a href="https://onlinelibrary.wiley.com/doi/10.1111/cgf.70348" class="badge"><i class="fas fa-file-alt"></i>Paper</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex4')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex4" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex4')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@article{https://doi.org/10.1111/cgf.70348,
  author = {Son, Jooeun and Ryu, Nuri and Kim, Gyoonseo and Lee, Joo Ho and Lee, Seungyong},
  title = {Neural Local Inter-reflection Modeling for Garment Fold Rendering},
  journal = {Computer Graphics Forum},
  volume = {n/a},
  number = {n/a},
  pages = {e70348},
  keywords = {CCS Concepts, • Computing methodologies → Rendering},
  doi = {https://doi.org/10.1111/cgf.70348},
  url = {https://onlinelibrary.wiley.com/doi/abs/10.1111/cgf.70348},
  eprint = {https://onlinelibrary.wiley.com/doi/pdf/10.1111/cgf.70348},
  year = {2026},
}
        </pre>
      </div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/spl_thumb.png" alt="Image description" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>Edge-Aware Image Manipulation via Diffusion Models with a Novel Structure-Preservation Loss</h4>
      <div class="authors">Minsu Gong*, <strong>Nuri Ryu*</strong>, Jungseul Ok, Sunghyun Cho</div>
      <div class="conference"><strong>WACV</strong>, Tucson, Arizona, 2026 </div>
      <div class="links">
        <a href="https://gongms00.github.io/SPL-project-page/" class="badge"><i class="fas fa-external-link-alt"></i>Project</a>
        <a href="https://www.arxiv.org/abs/2601.16645" class="badge"><i class="fas fa-file-alt"></i>arXiv</a>
        <a href="https://github.com/gongms00/SPL" class="badge"><i class="fas fa-code"></i>Code</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex3')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex3" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex3')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@inproceedings{gong2026spl,
  title={Edge-Aware Image Manipulation via Diffusion Models with a Novel Structure-Preservation Loss},
  author={Gong, Minsu and Ryu, Nuri and Ok, Jungseul and Cho, Sunghyun},
  booktitle={Proceedings of the Winter Conference on Applications of Computer Vision (WACV)},
  year={2026},
}
        </pre>
      </div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/elevate3d.jpg" alt="Image description" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>Elevating 3D Models: High-Quality Texture and Geometry Refinement from a Low-Quality Model</h4>
      <div class="authors"><strong>Nuri Ryu</strong>, Jiyun Won, Jooeun Son, Minsu Gong, Joo-Haeng Lee, Sunghyun Cho</div>
      <div class="conference">ACM <strong>SIGGRAPH</strong>, Vancouver, Canada, 2025</div>
      <div class="links">
        <a href="http://cg.postech.ac.kr/research/Elevate3D" class="badge"><i class="fas fa-external-link-alt"></i>Project</a>
        <a href="https://www.arxiv.org/abs/2507.11465" class="badge"><i class="fas fa-file-alt"></i>arXiv</a>
        <a href="https://github.com/ryunuri/Elevate3D" class="badge"><i class="fas fa-code"></i>Code</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex2')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex2" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex2')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@inproceedings{10.1145/3721238.3730701,
author = {Ryu, Nuri and Won, Jiyun and Son, Jooeun and Gong, Minsu and Lee, Joo-Haeng and Cho, Sunghyun},
title = {Elevating 3D Models: High-Quality Texture and Geometry Refinement from a Low-Quality Model},
year = {2025},
isbn = {9798400715402},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3721238.3730701},
doi = {10.1145/3721238.3730701},
booktitle = {ACM SIGGRAPH 2025 Conference Papers},
articleno = {},
numpages = {12},
keywords = {3D model refinement, texture enhancement, geometry refinement, computer graphics, 3D vision},
location = {Vancouver, BC, Canada},
series = {SIGGRAPH '25}
}
        </pre>
      </div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/pop3d.jpg" alt="Image description" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>360° Reconstruction From a Single Image Using Space Carved Outpainting</h4>
      <div class="authors"><strong>Nuri Ryu</strong>, Minsu Gong, Geonung Kim, Joo-Haeng Lee, Sunghyun Cho</div>
      <div class="conference">ACM <strong>SIGGRAPH Asia</strong>, Sydney, Australia, 2023</div>
      <div class="links">
        <a href="http://cg.postech.ac.kr/research/POP3D" class="badge"><i class="fas fa-external-link-alt"></i>Project</a>
        <a href="https://arxiv.org/abs/2309.10279" class="badge"><i class="fas fa-file-alt"></i>arXiv</a>
        <a href="https://github.com/ryunuri/POP3D" class="badge"><i class="fas fa-code"></i>Code</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex1')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex1" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex1')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@inproceedings{10.1145/3610548.3618240,
  author    = {Ryu, Nuri and Gong, Minsu and Kim, Geonung and Lee, Joo-Haeng and Cho, Sunghyun},
  title     = {360° Reconstruction From a Single Image Using Space Carved Outpainting},
  year      = {2023},
  isbn      = {9798400703157},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  url       = {https://doi.org/10.1145/3610548.3618240},
  doi       = {10.1145/3610548.3618240},
  booktitle = {SIGGRAPH Asia 2023 Conference Papers},
  articleno = {75},
  numpages  = {11},
  location  = {Sydney, NSW, Australia},
  series    = {SA '23}
}
        </pre>
      </div>
    </td>
  </tr>
  <tr>
    <td class="publication-image">
      <img src="/assets/images/dr3d.jpg" alt="Image description" style="width: 100%;">
    </td>
    <td class="publication-details">
      <h4>Dr.3D: Adapting 3D GANs to Artistic Drawings</h4>
      <div class="authors">Wonjoon Jin, <strong>Nuri Ryu</strong>, Geonung Kim, Seung-Hwan Baek, Sunghyun Cho</div>
      <div class="conference">ACM <strong>SIGGRAPH Asia</strong>, Daegu, South Korea, 2022</div>
      <div class="links">
        <a href="https://jinwonjoon.github.io/dr3d/" class="badge"><i class="fas fa-external-link-alt"></i>Project</a>
        <a href="https://arxiv.org/abs/2211.16798" class="badge"><i class="fas fa-file-alt"></i>arXiv</a>
        <a href="https://jinwonjoon.github.io/dr3d/" class="badge"><i class="fas fa-code"></i>Code</a>
        <a href="javascript:void(0);" class="badge" onclick="toggleBibtex('bibtex0')"><i class="fas fa-book"></i>BibTeX</a>
      </div>
      <div id="bibtex0" class="bibtex">
        <button class="copy-btn" onclick="copyBibtex('bibtex0')"><i class="fas fa-copy"></i> Copy</button>
        <pre class="bibtex-content">
@inproceedings{10.1145/3550469.3555422,
  author = {Jin, Wonjoon and Ryu, Nuri and Kim, Geonung and Baek, Seung-Hwan and Cho, Sunghyun},
  title = {Dr.3D: Adapting 3D GANs to Artistic Drawings},
  year = {2022},
  isbn = {9781450394703},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3550469.3555422},
  doi = {10.1145/3550469.3555422},
  booktitle = {SIGGRAPH Asia 2022 Conference Papers},
  articleno = {9},
  numpages = {8},
  location = {Daegu, South Korea},
  series = {SA '22}
}
        </pre>
      </div>
    </td>
  </tr>
</table>
