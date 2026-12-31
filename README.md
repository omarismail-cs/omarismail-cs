# Hi, I'm Omar

I'm a software developer in Ottawa.

<table>
  <tr>
    <td width="82"><a href="https://www.windriver.com"><img src="./images/wind-river.png" width="56" alt="Wind River logo" /></a></td>
    <td><strong>Wind River</strong> · Cloud software engineering intern<br />I work on <a href="https://www.starlingx.io">StarlingX</a>, an open-source platform that runs Kubernetes on edge servers.</td>
  </tr>
  <tr>
    <td width="82"><a href="https://carleton.ca"><img src="./images/carleton.png" width="56" alt="Carleton University logo" /></a></td>
    <td><strong>Carleton University</strong> · Computer science student<br />AI and machine learning stream.</td>
  </tr>
</table>

[Website](https://omarismail.ca) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/omar-ismail-cs/) &nbsp;·&nbsp; [Email](mailto:omartamerismail1@gmail.com)

## Things I've built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/omarismail-cs/plot-armor"><img src="./images/plot-armor.png" alt="A feed with two spoilers hidden and one harmless post left alone" /></a>
      <h3><a href="https://github.com/omarismail-cs/plot-armor">Plot Armor</a></h3>
      <p>A Chrome extension that hides spoilers, even in posts that never name the show. Local rules go first, and an AI model decides the unclear ones.</p>
      <sub>JavaScript · OpenAI API · Supabase</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://padestrian.vercel.app"><img src="./images/padestrian.png" alt="A map of Ottawa rentals, coloured by what is within walking distance" /></a>
      <h3><a href="https://github.com/omarismail-cs/padestrian">padestrian</a></h3>
      <p>Apartment hunting in Ottawa without a car. It maps rentals and shows which ones are a real walk from groceries and transit.</p>
      <sub><a href="https://padestrian.vercel.app">Live app</a> · TypeScript · Next.js · Python · PostgreSQL<br />Map © Mapbox © OpenStreetMap</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/omarismail-cs/uftp"><img src="./images/uftp.png" alt="The receiver's live view in the terminal, with its buffer, speed and event log" /></a>
      <h3><a href="https://github.com/omarismail-cs/uftp">uftp</a></h3>
      <p>File transfer over UDP, written from scratch in C. It tracks every packet and resends only the ones that go missing, with a live view in the terminal.</p>
      <sub>C · sockets · CMake</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=rVRsBDbZ0IM"><img src="./images/vocular.png" alt="Vocular remembering a backpack left on an office chair" /></a>
      <h3><a href="https://github.com/omarismail-cs/vocular">Vocular</a></h3>
      <p>Helps visually impaired people avoid obstacles and find their things by voice. Built with two teammates at cuHacking.</p>
      <sub><a href="https://devpost.com/software/vocular">Devpost</a> · React · FastAPI · TensorFlow Lite · QNX</sub>
    </td>
  </tr>
</table>

## Open source

I have 8 patches merged into StarlingX's test framework ([see them in code review](https://review.opendev.org/q/owner:39427+status:merged)):

- [Passwords out of logs](https://github.com/starlingx/test/commit/11927f993b1c6a49567ae27c18e2b065c95883c8): hides secrets in test logs and keeps passwords off the command line
- [Any SR-IOV network](https://github.com/starlingx/test/commit/0c4a65f30819eaad0608a37f3a092a2ab6eea6b9): reads network names from Kubernetes instead of a fixed list
- [Helm test cleanup](https://github.com/starlingx/test/commit/006cfbc4f4607a3c2adbbcc3d033dd7b4a7d348f): one failed run no longer affects the next
- [Forced reboot](https://github.com/starlingx/test/commit/9fcf443c55324e9c7f0a5316ce53fc3b2aee69e6): the reboot test takes the server down at once instead of waiting minutes
- [Real restart times](https://github.com/starlingx/test/commit/8b96bc070f613f83e238e3c51cdf22a273346c41): measures recovery only after the server has really restarted
- [Standalone analytics](https://github.com/starlingx/test/commit/a727ef37a76565f9e2b56dabf4cc4256c78f1afa): analytics setup also works without a distributed cloud
- [Smaller VDU setup](https://github.com/starlingx/test/commit/8a925008826f0d0d032228167b0adcd3cc641661): installs only what the test needs by default
- [Longer VDU download](https://github.com/starlingx/test/commit/a4311a978afed03b15d82ede3b56f2a903a818ef): a 5 GB download no longer gets cut off halfway

## Up next

[backpost](https://github.com/omarismail-cs/backpost), a webhook delivery service in Go and PostgreSQL. It's in the early stages.
