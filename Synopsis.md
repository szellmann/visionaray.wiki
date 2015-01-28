Visionaray is a cross-platform ray tracing framework.

The basic building blocks of a Visionaray application are _kernels_ and _schedulers_.

Kernels describe the control flow of a single ray or a _packet_ of rays (i.e. a group of rays that form a logical group to exploit memory coherence).

`
template <typename C, typename Params, typename R>
struct kernel
{
    VSNRAY_FUNC C operator()(R ray, Params const& params) const
    {
        typedef typename R::scalar_type scalar_type;

        C bg_color
        (
            scalar_type(0.1),
            scalar_type(0.4),
            scalar_type(1.0),
            scalar_type(1.0)
        );


        C shaded_clr(scalar_type(0.0));

        auto hit_rec = closest_hit(ray, params.prims.begin, params.prims.end);

        if (any(hit_rec.hit))
        {
            auto surf = get_surface(params, hit_rec);

            for (auto it = params.lights.begin; it != params.lights.end; ++it)
            {
                auto sr     = make_shade_record<Params, scalar_type>();
                sr.active   = hit_rec.hit;
                sr.view_dir = -ray.dir;
                sr.light    = it;
                auto clr    = surf.shade(sr);

                shaded_clr += select( hit_rec.hit, C(clr, scalar_type(1.0)), bg_color );
            }

            return shaded_clr;
        }
        else
        {
            return bg_color;
        }
    }
};
`