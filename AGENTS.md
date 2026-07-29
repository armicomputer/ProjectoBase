import { cp, mkdir, rm, access } from "node:fs/promises";
import { join } from "node:path";

const root = process.cwd();
const output = join(root, ".deploy");
const publicFiles = [
  "index.html",
  "404.html",
  "robots.txt",
  "sitemap.xml",
  "site.webmanifest",
  "assets"
];

await rm(output, { recursive: true, force: true });
await mkdir(output, { recursive: true });

for (const item of publicFiles) {
  const source = join(root, item);
  const destination = join(output, item);
  try {
    await access(source);
    await cp(source, destination, { recursive: true });
  } catch {
    // Archivo opcional todavía no creado.
  }
}

console.log("Deployment limpio creado en .deploy");
