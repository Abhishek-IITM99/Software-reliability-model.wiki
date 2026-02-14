---------------------------------------------------------------------------
StopIteration                             Traceback (most recent call last)
Cell In[6], line 14
     11 # --- 1. WHITE BOX: Bayesian Network ---
     12 # It shows exact dependencies (Arrows)
     13 axes[0, 0].set_title("1. Bayesian Network (White Box)\nClear Causal Structure", fontsize=14, fontweight='bold', color='green')
---> 14 nx.draw(model, with_labels=True, ax=axes[0, 0], 
     15         node_size=3000, node_color="lightblue", 
     16         font_size=10, font_weight="bold", arrowsize=20)
     18 # --- 2. GRAY BOX: Random Forest ---
     19 # Shows one tree out of 100. Readable, but massive.
     20 axes[0, 1].set_title("2. Random Forest (Gray Box)\nComplex Flowchart of Rules", fontsize=14, fontweight='bold', color='gray')

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\networkx\drawing\nx_pylab.py:126, in draw(G, pos, ax, **kwds)
    123 if "with_labels" not in kwds:
    124     kwds["with_labels"] = "labels" in kwds
--> 126 draw_networkx(G, pos=pos, ax=ax, **kwds)
    127 ax.set_axis_off()
    128 plt.draw_if_interactive()

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\networkx\drawing\nx_pylab.py:315, in draw_networkx(G, pos, arrows, with_labels, **kwds)
    312     pos = nx.drawing.spring_layout(G)  # default to spring layout
    314 draw_networkx_nodes(G, pos, **node_kwds)
--> 315 draw_networkx_edges(G, pos, arrows=arrows, **edge_kwds)
    316 if with_labels:
    317     draw_networkx_labels(G, pos, **label_kwds)

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\networkx\drawing\nx_pylab.py:1061, in draw_networkx_edges(G, pos, edgelist, width, edge_color, style, alpha, arrowstyle, arrowsize, edge_cmap, edge_vmin, edge_vmax, ax, arrows, label, node_size, nodelist, node_shape, connectionstyle, min_source_margin, min_target_margin, hide_ticks)
   1059     for i in range(len(edgelist)):
   1060         arrow = fancy_arrow_factory(i)
-> 1061         ax.add_patch(arrow)
   1062         edge_viz_obj.append(arrow)
   1064 # update view after drawing

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\axes\_base.py:2492, in _AxesBase.add_patch(self, p)
   2490 if p.get_clip_path() is None:
   2491     p.set_clip_path(self.patch)
-> 2492 self._update_patch_limits(p)
   2493 self._children.append(p)
   2494 p._remove_method = self._children.remove

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\axes\_base.py:2510, in _AxesBase._update_patch_limits(self, patch)
   2507 if (isinstance(patch, mpatches.Rectangle) and
   2508         ((not patch.get_width()) and (not patch.get_height()))):
   2509     return
-> 2510 p = patch.get_path()
   2511 # Get all vertices on the path
   2512 # Loop through each segment to get extrema for Bezier curve sections
   2513 vertices = []

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\patches.py:4465, in FancyArrowPatch.get_path(self)
   4462 """Return the path of the arrow in the data coordinates."""
   4463 # The path is generated in display coordinates, then converted back to
   4464 # data coordinates.
-> 4465 _path, fillable = self._get_path_in_displaycoord()
   4466 if np.iterable(fillable):
   4467     _path = Path.make_compound_path(*_path)

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\patches.py:4478, in FancyArrowPatch._get_path_in_displaycoord(self)
   4476     posB = self._convert_xy_units(self._posA_posB[1])
   4477     (posA, posB) = self.get_transform().transform((posA, posB))
-> 4478     _path = self.get_connectionstyle()(posA, posB,
   4479                                        patchA=self.patchA,
   4480                                        patchB=self.patchB,
   4481                                        shrinkA=self.shrinkA * dpi_cor,
   4482                                        shrinkB=self.shrinkB * dpi_cor
   4483                                        )
   4484 else:
   4485     _path = self.get_transform().transform_path(self._path_original)

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\patches.py:2837, in ConnectionStyle._Base.__call__(self, posA, posB, shrinkA, shrinkB, patchA, patchB)
   2831 path = self.connect(posA, posB)
   2832 path = self._clip(
   2833     path,
   2834     self._in_patch(patchA) if patchA else None,
   2835     self._in_patch(patchB) if patchB else None,
   2836 )
-> 2837 path = self._clip(
   2838     path,
   2839     inside_circle(*path.vertices[0], shrinkA) if shrinkA else None,
   2840     inside_circle(*path.vertices[-1], shrinkB) if shrinkB else None
   2841 )
   2842 return path

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\patches.py:2815, in ConnectionStyle._Base._clip(self, path, in_start, in_stop)
   2813 if in_start:
   2814     try:
-> 2815         _, path = split_path_inout(path, in_start)
   2816     except ValueError:
   2817         pass

File C:\ProgramData\miniconda3\envs\abhi_zeiss\lib\site-packages\matplotlib\bezier.py:359, in split_path_inout(path, inside, tolerance, reorder_inout)
    356 from .path import Path
    357 path_iter = path.iter_segments()
--> 359 ctl_points, command = next(path_iter)
    360 begin_inside = inside(ctl_points[-2:])  # true if begin point is inside
    362 ctl_points_old = ctl_points

StopIteration: 