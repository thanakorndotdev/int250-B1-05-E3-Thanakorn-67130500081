<template>
  <div class="flex items-center justify-center min-h-screen bg-slate-100">
    <div class="bg-white p-10 rounded-3xl shadow-2xl">
      <div class="flex flex-col md:flex-row items-center justify-between mb-8 space-y-6 md:space-y-0">
        <div class="flex items-center border-b-2 border-zinc-200 py-2 w-64">
          <span class="text-zinc-400">Search</span>
        </div>
        
        <div class="flex space-x-6 text-zinc-500 font-medium">
          <a href="#" class="hover:text-black">Vector</a>
          <a href="#" class="hover:text-black border-b-2 border-black">Illustrations</a>
          <a href="#" class="hover:text-black">Images</a>
          <a href="#" class="hover:text-black">Icons</a>
        </div>

        <button class="bg-black text-white px-8 py-3 rounded-lg hover:bg-zinc-800 transition duration-300">
          Upload
        </button>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1481349518771-20055b2a7b24" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1518770660439-4636190af475" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1502672260266-1c1ef2d93688" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1449824913935-59a10b8d2000" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
        <div class="overflow-hidden rounded-xl h-48 w-72 bg-gray-200">
          <img src="https://images.unsplash.com/photo-1500628539100-21827d471fec" class="object-cover w-full h-full hover:scale-110 duration-500" />
        </div>
      </div>
    </div>
  </div>
</template>