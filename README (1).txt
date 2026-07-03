document.querySelectorAll('a[href="#"]').forEach(link => {
  link.addEventListener('click', event => event.preventDefault());
});

const searchInput = document.querySelector('#globalSearch');
const cards = document.querySelectorAll('.quick-card');

searchInput?.addEventListener('input', () => {
  const term = searchInput.value.toLowerCase().trim();

  cards.forEach(card => {
    const text = card.innerText.toLowerCase();
    card.style.display = text.includes(term) || term === '' ? 'block' : 'none';
  });
});
