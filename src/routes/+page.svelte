<script>

// autor: ivan jesus rojas chaparro
// experimento chat p2p

import { onMount } from 'svelte';
import { createHelia } from 'helia';
import { strings } from '@helia/strings';
import { CID } from 'multiformats/cid';
import { peerIdFromCID } from '@libp2p/peer-id';
import { toString as str } from 'uint8arrays/to-string';
import { concat } from 'uint8arrays/concat';

let h = null;
let s = null;
let cid = $state("");
let protocolostr = "/superchat/1.0.0";
let stream = null;
let buscan=$state("");

onMount(async () => {

h = await createHelia();
await h.start();
s = strings(h);
protocolo ();

});

let codigo = $state("");
let msg = $state("");

let mensaje = $state([]);

async function anunciar() {
if(encontrado == true) return;
try{
 
 console.log(cid);
 await h.routing.provide(CID.parse(cid),{signal: AbortSignal.timeout(30_000) });
 console.log("anunciando...");

}catch(e){
console.log(e.message);
}
}

let encontrado = $state(false);

async function buscar() {
if(encontrado == true) return;
try{
 
 console.log(cid);
 for await (let item of h.routing.findProviders(CID.parse(cid),{signal: AbortSignal.timeout(30_000) }) ) {
 
 if( item.fallback == true ) continue;
 if( item.id.toString() == h.libp2p.peerId.toCID().toString() ) continue;
 
 try {
 	stream = await h.libp2p.dialProtocol( peerIdFromCID( item.id ), protocolostr, {
 		runOnLimitedConnection: true,
 		signal: AbortSignal.timeout(30_000)
 	});
 	console.log("conectado:", item.id.toString());
 	mensaje.push( "Ya estas conectado a: " + item.id.toString() );
 	// stream.send( new TextEncoder().encode( "Ya estas conectado a: " + item.id.toString() ) );
 	encontrado = true;
 	console.log("dialProtocol: conectado");
 	buscan="";
 	break;
 }catch(e){
 	console.log("dialProtocol:", e.message);
 	encontrado = false;
 }
 
 console.log(item);
 console.log("buscar...");
 
 }

}catch(e){
console.log(e.message);
}
}


async function protocolo () {

await h.libp2p.handle(protocolostr, async (stream, connection) => {
	
	let l = [];
	for await ( let chunk of stream ) {
	 l.push( chunk.subarray() );
	 try{
	 console.log( str(concat(l)) );
	 mensaje.push(str(concat(l)));
	 l = [];
	 let caja = document.getElementById("caja");
	 if(caja) caja.scrollTo(0,999999);
	 }catch(e){}
	}

},{ runOnLimitedConnection: true });

}

</script>

{#if cid.length <= 0}
<p class="mx-2">Nombre de chat (cualquier nombre para identificar el chat)</p>
<input type="text" bind:value={codigo} class="border rounded mx-2 mt-2 p-2 shadow" placeholder="..." />
<button class="bg-orange-300 rounded-sm px-3 py-2 hover:bg-orange-400 shadow" onclick={async () => {

let c = await s.add(codigo);
cid = c.toString();
anunciar();
buscar();
setInterval( anunciar, 60000 );
setInterval( buscar, 60000 );
buscan="Conectando... (Esto puede tardar un poco espera por favor)";

}} >Conectar</button>
{:else}
<p class="mx-2 my-2">Identificador de chat: {cid}</p>
{/if}
<p class="mx-2">{buscan}</p>

<div id="caja" class="border mx-2 my-9 p-5 shadow-sm overflow-auto h-[300px]">
	{#each mensaje as item, i}
	  <div class="my-4 {i%2==0? 'bg-amber-300' : 'bg-lime-300'} p-3 rounded-sm shadow">{item}</div>
	{/each}
	<div class="h-[50px]"></div>
</div>

{#if encontrado == true}
<input type="text" bind:value={msg} class="border rounded mx-2 mt-2 p-2 shadow" placeholder="..." />
<button class="bg-orange-300 rounded-sm px-3 py-2 hover:bg-orange-400 shadow" onclick={() => {
if(stream){
mensaje.push( msg );
let caja = document.getElementById("caja");
if(caja) caja.scrollTo(0,999999);
stream.send( new TextEncoder().encode( msg ) );
msg="";
}
}} >Enviar</button>
{/if}




