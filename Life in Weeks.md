---
title: Life in Weeks
tags: [life, reflection]
cssclasses: [life-grid]
birth: 1995-01-01
maxAge: 70
---

# Life in Weeks

> *"Your life in weeks. Each box is one week. Fill it wisely."*

```dataviewjs
const birthStr = dv.current().birth;
if (!birthStr) {
  this.container.createEl("p", { text: "Set your birth date in frontmatter: birth: YYYY-MM-DD" });
} else {
  const birth = birthStr.toJSDate ? birthStr.toJSDate() : new Date(String(birthStr));
  const today = new Date();
  const totalDays = Math.floor((today - birth) / (1000 * 60 * 60 * 24));
  const totalWeeks = Math.floor(totalDays / 7);
  const livedYears = Math.floor(totalWeeks / 52);
  const livedRemaining = totalWeeks % 52;
  const maxAge = dv.current().maxAge || 70;
  const maxWeeks = maxAge * 52;
  const container = this.container;
  const birthFmt = birth.toLocaleDateString("en-US", {day:"numeric",month:"long",year:"numeric"});
  const todayFmt = today.toLocaleDateString("en-US", {day:"numeric",month:"long",year:"numeric"});
  const info = container.createEl("p");
  info.innerHTML = `Born: <b>${birthFmt}</b> | Today: <b>${todayFmt}</b> | Age: <b>${livedYears} years, ${livedRemaining} weeks</b>`;
  const legend = container.createEl("div", { cls: "legend" });
  legend.createEl("span", { cls: "leg-lived" });
  legend.appendText(" Weeks lived    ");
  legend.createEl("span", { cls: "leg-current" });
  legend.appendText(" This week    ");
  legend.createEl("span", { cls: "leg-future" });
  legend.appendText(" Weeks remaining");
  const table = container.createEl("table", { cls: "life-table" });
  const thead = table.createEl("tr");
  thead.createEl("th", { cls: "label" });
  for (let w = 1; w <= 52; w++) {
    const th = thead.createEl("th");
    if (w % 10 === 0) th.setText(String(w));
  }
  for (let year = 0; year <= maxAge; year++) {
    const tr = table.createEl("tr");
    const label = tr.createEl("td", { cls: "label" });
    if (year % 5 === 0) label.setText(String(year));
    for (let week = 0; week < 52; week++) {
      const isCurrent = year === livedYears && week === livedRemaining;
      const isLived = year < livedYears || (year === livedYears && week < livedRemaining);
      const cls = isCurrent ? "current" : isLived ? "lived" : "future";
      tr.createEl("td", { cls });
    }
  }
  const footer = container.createEl("p");
  footer.innerHTML = `Weeks lived: <b>${totalWeeks}</b> / ${maxWeeks} (${Math.floor(totalWeeks * 100 / maxWeeks)}%)`;
}
```
