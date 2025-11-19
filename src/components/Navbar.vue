<template>
  <nav
    data-bs-theme="dark"
    class="navbar navbar-expand-lg bg-primary navbar navbar-expand navbar-light"
  >
    <div class="container">
      <a href="/" class="navbar-brand">Story-Board</a>
      <div class="nav-item dropdown collapse navbar-collapse">
        <a
          class="nav-link dropdown-toggle"
          data-bs-toggle="dropdown"
          href="#"
          role="button"
          aria-haspopup="true"
          aria-expanded="false"
          >Yu-Gi-Oh</a
        >
        <div class="dropdown-menu">
          <a class="dropdown-item" href="/Tierlist">Tierlist</a>
          <a class="dropdown-item" href="/Numbers-Evaille">Numbers Eveil</a>
          <a class="dropdown-item" href="/yugioh-converter"
            >Yu-Gi-Oh Converter</a
          >
          <a class="dropdown-item" href="/ow-the-edge">Ow the Edge</a>
        </div>
      </div>
      <div class="d-flex clipping-container">
        <button class="btn btn-outline-light">Help ?</button>
      </div>
    </div>
  </nav>
</template>
