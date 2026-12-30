# LngN Core v1 Standard Library Index

> Default `/ pure`; `T:Storable`; `a=mut Allocator`; `m=mut self`(else `self`); `mv=move`; `len()->usize`(except `GpuSlice->u32`); `Self`=enclosing type(doc only,not keyword). Calls:`Type.[T].new(..)`,`x.f.[T](..)`. Don't invent APIs; use `_?`.

```text
[std.prelude]
fma(a,b,c)->T; min_num/max_num/min_nan/max_nan(a,b)->T; swap[T](mut T,mut T); trap(StaticStr)(diverges)
for_each[T,effect E](Slice[T],mut fn(T)/E)/E; zip(a,b)
par_reduce[T,Acc](Slice[T],Acc,fn(T)->Acc,fn(Acc,Acc)->Acc)->Acc (std.parallel)
Interfaces: Eq,Ordered
Option[T]: .Some(T)|.None; is_some/is_none()->bool; unwrap_or(T)->T
Result[T,E]: .Ok(T)|.Err(E); is_ok/is_err()->bool; map_err[F,effect Ef](mv self,fn(E)/Ef->F)/Ef->Result[T,F]
Range[T]; NonZero[T]: new(T)->Option[Self],get()->T; FnPtr[Sig]; FnHandle[Sig]: of(fn_item)->Self,call(...)/E->Ret
le_*/be_*(u16..64/i16..64/f32..64): from(Prim)->Self,get()->Prim
std.sync.Atomic[T](bool/i32/u32/i64/u64/usize; O=Ordering:.Relaxed|.Acquire|.Release|.AcqRel|.SeqCst):
  new(T),load(O)->T,store(m,T,O),fetch_add(m,T,O)->T,compare_exchange(m,T,T,O,O)->Result[T,T]
Int: MIN/MAX/BITS,to_<I>_checked/sat/trunc(int-only),to_i64/u64,to_f32_lossy/f64,shl_checked/shr_checked(u32)
Float: to_<I>_sat(NaN->0),to_<I>_checked(no _trunc),to_f32_lossy/f64,is_finite/is_nan,bit_eq,to_bits/from_bits

[std.math,std.math.fast]
CORE-MATH(@fp(strict),f32/f64): sin,cos,tan,asin,acos,atan2(y,x),exp,log,pow(x,y),cbrt,hypot(x,y),sqrt,abs,floor,ceil,round,clamp(x,lo,hi),lerp(a,b,t)
std.math.fast(@fp(fast)/@gpu): sin,cos,exp,log,rcp,rsqrt
vec2..4/ivec2..4/uvec2..4(.ZERO,.ONE): dot->f32,cross(vec3,vec3)->vec3,length/length_sq->f32,normalize->V,distance->f32,reflect->V,is_finite()->bool
mat4(col-major,.IDENTITY): perspective(fov,asp,n,f),look_at(eye,at,up),from_trs(vec3,quat,vec3),mul(mat4,mat4),mul_vec4(mat4,vec4)->vec4,transpose,inverse->Option[mat4]
quat(.IDENTITY): from_axis_angle(vec3,f32),slerp(q,q,f32),mul(q,q),rotate(q,vec3)->vec3,normalize
simd[T,N]&mask[N]: splat(v),load(Slice[T]),store(mut Slice[T]),shuffle[...](a,b),select(mask[N],a,b),reduce_add_ordered->T,reduce_add_fast->T(@fp(fast))

[std.alloc,std.mem]
Allocator: std.mem.system_alloc()->Allocator
ArenaBacking: new(a,usize)/alloc->Self,capacity()->usize
Arena: list[T](m,usize)->TempList[T](try_list->Option[...]),slice[T](m,usize)->TempSlice[T](try_slice->Option[...]),remaining()->usize
TempList[T]: push(m,mv T),try_push(m,mv T)->bool,pop(m)->Option[T],len(),cap()->usize,as_slice()->Slice[T],clone_into(a)/alloc->Array[T]
TempSlice[T]: len(),as_slice()->Slice[T],clone_into(a)/alloc->Array[T]

[std.collections]
Slice[T]/MutSlice[T]: empty()->Slice[T],len(),is_empty()->bool,swap(m,usize,usize),split_at_mut(m,usize)->(MutSlice[T],MutSlice[T]),clone_into(a)/alloc->Array[T]
Array/soa Array[T]: new(a)/alloc,with_cap(a,usize)/alloc,push(m,mv T)/alloc,pop(m)->Option[T],len(),clear(m),as_slice()->[soa] Slice[T],clone(a)/alloc->Self
FixedArray[T,N]: new(),push/try_push(m,mv T),pop/len/clear/as_slice
Handle[T]: .INVALID,index()->u32,gen()->u32,is_valid()->bool
Pool/soa Pool[T](H=Handle[T]): new(a)/alloc,insert(m,mv T)/alloc->H,remove(m,H)->Option[T],get(H)->Option[Ref[T]],get_mut(m,H)->Option[MutRef[T]],get_unchecked(H)/unsafe->Ref[T],len(),as_slice(soa only)->soa Slice[T]
FixedPool/soa FixedPool[T,N]: new(),try_insert(m,mv T)->Option[Handle[T]],remove/get/get_mut/len,as_slice(soa only)
OrderedMap[K:Ordered+Eq,V]: new(a)/alloc,insert(m,mv K,mv V)/alloc->Option[V],get(K)->Option[Ref[V]],get_mut(m,K)->Option[MutRef[V]],remove(m,K)->Option[V],len()
SnapshotSlab[BYTES]&SlabRef[T](R=SlabRef[T]): new(),alloc[T](m,mv T)->Option[R],get[T](R)->Option[Ref[T]],get_mut[T](m,R)->Option[MutRef[T]],reset(m),used_bytes()->usize
Str/StaticStr/String: len(),as_bytes()->Slice[u8],String.from_str(Str,a)/alloc->String,push_str(m,Str)/alloc

[std.gpu](/gpu)
GpuSlice[T]: len()->u32,s[u32]; GpuRef[T]: get()->T+.field
workgroup_barrier(),storage_barrier(),sample(tex,smp,vec2)->vec4(uniform E0515),tex_load(tex,ivec2,u32)->vec4,discard()
atomic_add,atomic_min,atomic_max,atomic_cas(@storage(read_write)/@workgroup u32/i32)
GpuDevice.create_buffer[T](m,u32)/alloc+gpu->GpuBuffer[T]; GpuUploadSlice[T]; GpuReadback[T]; Pipeline
CmdEncoder: bind[B](m,B),dispatch(m,u32,u32,u32),submit(mv self)/io+gpu
Enums: TexFormat,DepthMode,BlendMode,CullMode,Topology

[std.io,std.fs,std.net,std.app](/io)
std.io: println(Str),eprintln(Str); std.fmt: format_into(mut TempList[u8],StaticStr,...)/pure->Str
std.fs: read_all(Str,a)/alloc+io->Result[Array[u8],IoErr],write_all(Str,Slice[u8])->Result[unit,IoErr]
std.net(SA=SocketAddr; net->Result[...,NetErr]): SA.v4([u8;4],u16)/pure->SA; TcpStream.connect(SA)->Self
  UdpSocket: bind(SA)->Self,send_to(Slice[u8],SA)->usize,recv_from(mut Slice[u8])->(usize,SA)
std.app: interface App{init(m,a)/alloc+io;tick(m,f32)/pure;render(m)/gpu+io;shutdown(m)}; run[A:App](mv A)/alloc+io+gpu

[std.ffi](/unsafe)
ptr_of[T](T)->Ptr[T]; mut_ptr_of[T](mut T)->MutPtr[T]
Ptr/MutPtr[T]: null()/pure,is_null()/pure->bool,offset(isize)->Self,read()->T,write(mv T),as_slice(usize)->Slice[T]
CStr: from_ptr(Ptr[u8])->CStr,to_str()/pure->Result[Str,Utf8Err],as_ptr()/pure->Ptr[u8]
```
