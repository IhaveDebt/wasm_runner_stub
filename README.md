/**
 * WebAssembly Runner Stub (wasm_runner_stub.ts)
 *
 * Loads a WebAssembly module from disk and runs an exported function in a safe-ish context.
 * For demo: expects a small wasm that exports 'run' or similar. Handles memory-viewing.
 *
 * Note: Do not load untrusted wasm in production without proper sandboxing.
 *
 * Run: ts-node src/wasm_runner_stub.ts [path_to_wasm]
 */

import fs from 'fs';
import path from 'path';

async function runWasm(file: string) {
  const buf = fs.readFileSync(file);
  const module = await WebAssembly.compile(buf);
  const memory = new WebAssembly.Memory({ initial: 2, maximum: 10 });
  const imports = {
    env: {
      memory,
      // minimal imports
      abort: () => { throw new Error('abort called from wasm'); },
      console_log: (ptr: number, len: number) => {
        const bytes = new Uint8Array(memory.buffer, ptr, len);
        console.log(new TextDecoder().decode(bytes));
      }
    }
  };
  const inst = await WebAssembly.instantiate(module, imports);
  // try to run 'run' or '_start'
  if ((inst.exports as any).run) {
    const r = (inst.exports as any).run();
    console.log('run() returned', r);
  } else if ((inst.exports as any)._start) {
    try { (inst.exports as any)._start(); } catch (e) { console.warn('start threw', e); }
  } else {
    console.log('No entrypoint found. Exports:', Object.keys(inst.exports));
  }
}

// demo: try to load file if provided
if (require.main === module) {
  const file = process.argv[2] || path.join(__dirname, '../sample.wasm');
  if (!fs.existsSync(file)) {
    console.log('No wasm given and sample not found:', file);
    process.exit(0);
  }
  runWasm(file).catch(e => console.error('WASM run error', e));
}
